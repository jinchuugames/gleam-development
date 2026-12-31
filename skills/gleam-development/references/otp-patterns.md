# OTP patterns

Load this when you are about to add a process, a supervisor, shared mutable
state, or a long-lived timer.

## First question: does this need to be a process?

| Need | Use |
| --- | --- |
| Pure transformation | a function |
| State for the duration of a request | a value passed in and returned |
| State shared by several callers | a store the caller owns, or a process |
| Concurrency | `gleam/otp/actor` or supervised tasks |
| Crash isolation or restart policy | a supervisor |
| Periodic work | a supervised actor with a timer |

An ordinary module holding a `Dict` that the caller passes in is usually the
right answer — deterministic, testable, and identical on the JavaScript target.
A process is justified when state must be shared concurrently, must outlive the
call, or must be supervised.

## If a process is justified

- Put the pure rules in their own module; the actor is a thin shell that
  receives a message, applies the rule, and continues with the new state.
- Keep the message type small and explicit: one custom type per actor.
- Model the actor's state as a custom type, not a tuple of loose values.
- Return `Next` from the handler: `actor.continue(state)` or `actor.stop()`.
- Expose a small client API (send a message, wait for a reply) instead of
  leaking pids to callers.
- Supervision belongs with the application boundary: build the supervisor in
  the entry module, not inside library code.

Verified surface in `gleam_otp 1.3.0` (pinned versions change; re-check with
`"$gleam_api" module gleam/otp/actor`):

- `gleam/otp/actor`: `actor.start`, `actor.continue`, `actor.stop`; `Next`
  is opaque, built with `actor.continue(state)` or `actor.stop()`; `Started(data)`
  is the public constructor for a started actor.
- `gleam/otp/static_supervisor`: `new(strategy)`, `Strategy(OneForOne,
  OneForAll, RestForOne)`, builder functions such as `restart_tolerance`,
  `auto_shutdown`.
- `gleam/erlang/process`: `Subject(message)`, `new_name`, `named_subject`,
  `send`, `receive`, `spawn`.

Check every name and signature with `gleam-api` before use — this list is a map
of what exists, not a substitute for the signature.

## Own messages in a `glisten` handler

Return the selector from `on_init`. `glisten` 9.0.1 ignores
`glisten.with_selector` in the loop: it compiles, but the connection process
discards your messages as unexpected.

```gleam
// Sends the handler `glisten.User(Nil)` after ten seconds.
fn on_init(_connection) {
  let idle = process.new_subject()
  process.send_after(idle, 10_000, Nil)
  #(Nil, Some(process.new_selector() |> process.select(idle)))
}
```

If you learn later what to listen for, create the subject in `on_init`, keep it
in the state, and give it to the sender. For a newer version, check if
`glisten/internal/handler` still binds `Continue(next_state, _selector)`.

## Send to a process that can be gone

`process.send` panics if no process has the name of a named subject. A restart of
the actor leaves such a gap. A check before the send does not help, because `send`
looks the name up again:

```gleam
// Wrong: the actor can end between the check and the send.
case process.subject_owner(subject) {
  Ok(_) -> process.send(subject, message)
  Error(Nil) -> Nil
}
```

Look the name up once, and send to that process:

```gleam
/// Sends to the process that has `name` now.
///
/// ### Errors
///
/// - `Error(Nil)` if no process has the name.
pub fn send_if_running(
  name: Name(message),
  message: message,
) -> Result(Nil, Nil) {
  case process.named(name) {
    Ok(pid) -> {
      let _ = send_to_pid(pid, #(name, message))
      Ok(Nil)
    }
    Error(Nil) -> Error(Nil)
  }
}

@external(erlang, "erlang", "send")
fn send_to_pid(pid: Pid, message: #(Name(message), message)) -> Dynamic
```

`gleam_erlang` 1.3.0 builds the same `#(name, message)` tuple. That shape is
internal, so test the helper against a real actor and check it after an update. A
process that ends after the lookup still loses the message, without a panic.

`process.call` also panics: when no reply comes in time, when the other process
ends first, and when no process has the name. If the caller must continue,
create a reply subject and send the request with `send_if_running`. Then wait with
`process.receive`, which returns `Error(Nil)` at the time limit.

## One winner for a claim

Do not use a successful file delete as proof that only one caller won. On macOS,
two callers that run `simplifile.delete_file` at the same time can both get
`Ok(Nil)`. Send each claim to one actor that checks and deletes, or keep the claim
in a database transaction.

## Smells

- A process with no concurrent callers: pass the state instead.
- A global named process used as a mutable variable: it hides dependency order
  and makes tests order-dependent.
- `actor` inside a domain module: the domain becomes untestable without a
  runtime.
- One supervisor per module: supervisors belong to application boundaries.
- Timers used as a scheduler when a plain function call would do.
- A check of a process, and then an action that assumes that it still runs.

## JavaScript target

`gleam_otp` and `gleam_erlang` are Erlang-specific. If the project also targets
JavaScript, keep the domain pure and gate the process layer behind
`@target(erlang)` modules or a separate entry module, and check that shared
modules do not import them.
