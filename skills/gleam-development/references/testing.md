# Testing

Load this when adding tests, fixing a failing test, or when a test run looks
too good to be true.

## Discovery: the failure mode to check first

`gleam test` runs `main` from the entry module `<project>_test`. With gleeunit,
that `main` calls `gleeunit.main()`, which scans `test/**/*.{gleam,erl}` and
runs every function whose name ends in `_test`.

Consequences, all verified:

- A test file under `test/` is discovered automatically; it does not need to be
  imported by the entry module.
- A test file outside `test/` (for example `src/foo_test.gleam`) is never run.
- If the entry module stops calling `gleeunit.main()`, `gleam test` still exits
  0 and no tests run.

So after running tests, read the summary line:

```
3 passed, no failures
```

If the count is lower than the number of `_test` functions you expect, or you
see `No tests found!`, treat the run as failed and find out why. Never "fix" a
red test by deleting it, renaming it out of discovery, or weakening its
assertion.

## Layout

```
test/
  <project>_test.gleam     # entry: pub fn main() { gleeunit.main() }
  <module>_test.gleam      # one per module is a good default
```

```gleam
// test/order_test.gleam
import gleeunit/should
import order_pipeline

pub fn empty_cart_is_rejected_test() {
  order_pipeline.validate([])
  |> should.be_error()
  |> should.equal(order_pipeline.EmptyCart)
}
```

Use `gleeunit/should` (`equal`, `not_equal`, `be_ok`, `be_error`, `be_some`,
`be_none`, `be_true`, `be_false`, `fail`) or plain `assert`. Both fail the test
on mismatch; `should` reads better in tables of cases.

## What a useful test asserts

- Behaviour, not implementation: the returned value, the `Result` variant, the
  state after a transition.
- Every branch of a `case` over a custom type, especially the rejection branch.
- The boundary of a range: zero, empty list, max, one element.
- One end-to-end sequence through the public API, so the modules are proven to
  fit together.
- A regression test when fixing a bug: fail before the fix, pass after.

Avoid: asserting that a function does not crash, snapshotting a formatted
string that nobody depends on, or testing a private helper through a public
wrapper when the helper's contract is already covered.

## Tests that pass for the wrong reason

A test can stay green when the code is wrong. Check for these faults.

1. After you add a branch, a field or a call, break it on purpose and run
   `gleam test`. At least one test must fail. Then undo the break.
2. Give each field and each row a different value. If the id equals the name,
   or the start time equals the end time, a swap of the two still passes.
3. Test both sides of each limit: the last value that passes and the first
   value that fails.
4. Assert the exact value or markup, not a substring that other text can also
   match. Also assert what must be absent. When you change the text, update the
   tests that check that the old text is absent.
5. An external in an `.erl` or `.mjs` file needs its own test, through the
   Gleam function that calls it. A green `gleam test` says nothing about an
   external that no test calls.
6. For JSON that you store or send, assert the exact text and decode it back. A
   round trip alone passes when the encoder and the decoder share a wrong key.
   Also test a missing key and an unknown tag.
7. Run the effect that an `update` function returns. A test that drops the effect
   and then asserts that nothing was sent cannot fail (`references/frontend.md`).

## Determinism

- No wall-clock, network, or randomness in tests without injection. Pass the
  clock or a seeded value in.
- Do not give a test server a fixed port. Two checkouts that run `gleam test`
  at the same time then fail with `Eaddrinuse`. Start it on port 0 and ask for
  the port that the system chose:
  - `mist`: `mist.port(0)`, and `mist.after_start` receives the port.
  - `glisten`: `glisten.start(0)` with `glisten.with_listener_name(name)`, then
    `glisten.get_server_info(name, 1000).port`.
- Dictionary and set iteration order is not guaranteed; sort before asserting
  when order is irrelevant.
- Do not depend on tests running in a particular order; gleeunit runs them all.

## Tests that fail at random

A test that passes alone and fails on a busy machine has a cause. Find the cause
before you change a limit. To reproduce it, add a `process.sleep` at the point
where a slow machine would stop. The old test must then fail, and the new test
must pass.

| Cause | Wrong | Right |
| --- | --- | --- |
| A fixed wait | `process.sleep(50)`, then assert | check the state in a loop with a limit |
| A short limit | `process.receive(subject, 500)` for a message that must come | a limit of seconds; the wait ends when the message comes, so a green run stays fast |
| First use loads code | the limit also pays for modules that the BEAM loads from disk | load the modules before the limit starts, with `code:ensure_modules_loaded/1` |
| A result that depends on chance | assert `damage > 0` after a random run | assert the relation that always holds, or use a fixture with one outcome |
| A fixture that ends by itself | stop a job that can finish before the test stops it | use a job that only the test can end |
| Time between two writes | assert a range for an amount that grows with time | set both times in the fixture and assert the exact amount |
| Data of another test | count all rows | count only the rows that this test made |

A helper that waits must return the last error, not a `Bool`. The failure then
shows what was wrong at the limit, for example `Timeout` or `ConnectionClosed`.

```gleam
fn wait_for(check: fn() -> Result(a, e), tries: Int) -> Result(a, e) {
  case check() {
    Error(_) if tries > 0 -> {
      process.sleep(20)
      wait_for(check, tries - 1)
    }
    result -> result
  }
}
```

## One process and one time limit (Erlang target)

Checked with `gleeunit` 1.11.0 on OTP 29. `gleeunit.main()` gives all test
modules to EUnit, which runs them in one process.

- A test has 50 seconds: the 5 seconds of EUnit, times the `ScaleTimeouts(10)` of
  `gleeunit`. One test over the limit stops the whole run. The tests after it do
  not run, so read the count of passed tests as well as the failure.
- If a test needs more time, end its name in `_test_` and return a `Timeout`.
  EUnit reads it as `{timeout, Seconds, Fun}` and also multiplies it by ten.

  ```gleam
  pub type Limit {
    Timeout(seconds: Int, body: fn() -> Nil)
  }

  pub fn a_long_run_test_() {
    use <- Timeout(60)
    run_all_orders()
  }
  ```

  The JavaScript runner of `gleeunit` skips a name that ends in `_test_`.
- A process or a connection pool that a test links stays open until the run ends.
  Many tests with a pool of ten can use all connections of the database. Give a
  test pool one connection, and stop it at the end of the test.
- `process.kill` on a linked process also ends the test process, and the run stops.
  Start a process that you intend to kill with `process.spawn_unlinked`.
- A failed assertion skips the clean-up lines below it, and later tests then find
  the leftover data. Put the clean-up in `exception.defer` (package `exception`).
  It does not run when EUnit kills a test at the time limit.

## Snapshots with `birdie`

`birdie.snap(content, title: "...")` fails the first time by design: it writes
`test/birdie_snapshots/<title_in_snake_case>.new` and waits for a review.

1. Run `gleam test`, then read each `.new` file. This is the only check that the
   snapshot is correct.
2. Run `gleam run -m birdie accept`. It accepts all new snapshots and needs no
   input. `gleam run -m birdie` alone is the interactive review.
3. Run `gleam test` again, and commit the `.accepted` files. A `.new` file in a
   commit is a snapshot that nobody accepted.

Give each snapshot its own title, because the file name comes from the title. Do not
accept a changed snapshot only to make the test pass.

## Both targets

When the project claims JavaScript support:

```sh
gleam test                            # erlang
gleam test --target javascript        # node by default; --runtime deno|bun
```

A test that passes on one target and fails on the other usually means a
target-specific external, a float/string formatting difference, or a process
API that does not exist in JavaScript. Fix the shared code, not the test.
