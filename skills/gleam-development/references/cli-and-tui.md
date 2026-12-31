# CLIs, glue scripts and terminal UIs

Load this when you write a command-line tool, a scheduled job or a terminal UI
in Gleam, or when you port one from another language.

## Choose a target

- Use the Erlang target for glue and services. OTP gives timers, concurrency
  and supervision. The cost is about 0.3 to 0.5 seconds of BEAM start, and the
  machine must have Erlang installed.
- Use the JavaScript target (Node or Bun) for a small CLI that must start at
  once. First check that every dependency supports JavaScript.

## Package the tool

- During development, run `gleam run -m <module> -- <args>`.
- `gleam export erlang-shipment` gives a directory that runs the program. Use it
  for services, and for any tool with a NIF dependency: an escript cannot load
  native code (see `beam-and-javascript.md`).
- An escript suits a pure Gleam CLI and gives one file.
- If a scheduler runs only shell scripts, call the shipment's `entrypoint.sh`
  from a two-line wrapper script.
- Common packages: `argv` for arguments, `envoy` for the environment,
  `simplifile` for files, `gleam_json` with `gleam/dynamic/decode` for JSON.
  Check each one with `gleam-api` before you use it.

## Make glue testable

- Pass the effects in as a record of functions (files, clock, processes,
  sending). Tests then use fakes, and the job logic (time windows, dedupe) gets
  tests that always give the same result.
- Keep a dry-run setting that prints a message in place of sending it.

## Port a program to Gleam

1. Record golden fixtures from the running program first: real inputs and
   byte-exact outputs.
2. Write the tests against those fixtures, then write the port.
3. Run the old and the new program side by side once on the same inputs. Keep a
   rollback that takes one step.

Traps that cost time in ports:

- A prefix with a trailing space never matches a trimmed line. If the old
  program skips lines that start with `"then "`, a line that is only `then`
  passes. Copy the exact test, and add a fixture line for it.
- JSON object key order: `decode.dict` loses it. See
  `stdlib-and-dependencies.md` if the output must be byte-identical.
- Generated ports are often several times longer than the original. Give a line
  budget, and check the line count before review.

## Terminal UIs

- `shore` (Hex) is an Elm-architecture TUI framework on the Erlang target:
  model, update, view, key bindings, inputs, tables. Its community is small, so
  check the date of the latest release.
- `etch` (Hex) is a lower-level terminal backend: raw mode, cursor, colours, key
  and mouse events. Use it with a small update and view loop when `shore` does
  not fit.
- Do not use `glerm`: nobody maintains it.
- For a polished TUI for other people, Go's Bubble Tea has more widgets and
  styling. For an internal tool, stay in Gleam.
