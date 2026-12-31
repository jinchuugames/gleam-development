# Standard library and dependencies

Load this when you need a function you have not used in this project, when you
are unsure which module owns a concept, or when the pinned versions matter.

## The rule

Never write a standard-library call from memory. Verify it:

```sh
"$gleam_api" sig gleam/list.fold        # exact signature, package, version
"$gleam_api" sig gleam/option.Some      # a constructor: prints its type
"$gleam_api" find <name>                # all public symbols with this name
"$gleam_api" search <purpose words>     # search names and documentation
"$gleam_api" type <TypeName>            # custom type, variants, fields
"$gleam_api" type <module.TypeName>     # the same, from one module only
"$gleam_api" module gleam/dict          # one line per public symbol
"$gleam_api" packages                   # compiler version + locked dependency versions
```

`sig` takes a module name, not a package name: `gleam/json.parse`, not
`gleam_json.parse`. If you write `package.name`, the script lists the modules of
that package.

Output names the owning package and its locked version, for example:

```
gleam_stdlib 1.0.5  gleam/dict  (build/packages/gleam_stdlib/src/gleam/dict.gleam:446)
  pub fn upsert(in dict: Dict(k, v), update key: k, with fun: fn(Option(v)) -> v) -> Dict(k, v)
```

That `1.0.5` is the version the compiler will actually use, taken from
`manifest.toml`. Documentation for a newer release is not evidence.

## Fallback order

1. Installed sources: `build/packages/<package>/src/**/*.gleam` and
   `src/**/*.gleam`. Offline, exact, no setup.
2. Compiler interfaces: `gleam export package-interface` for the current
   package (JSON with functions, types, and per-target capability flags), or
   `gleam build` to prove a call type-checks.
3. Version-pinned published docs:
   `https://hexdocs.pm/<package>/<version>/<module>.html`.
   Optional extra: `gleamdoc`, only when the project already depends on it —
   `gleam run -m gleamdoc -- search "<text>" --json=TRUE`.

If a symbol appears in none of these, it does not exist in this project.

## `gleam_stdlib` 1.0.5 module map

Verified for the pinned version: `gleam/bit_array`, `gleam/bool`,
`gleam/bytes_tree`, `gleam/dict`, `gleam/dynamic`, `gleam/dynamic/decode`,
`gleam/float`, `gleam/function`, `gleam/int`, `gleam/io`, `gleam/list`,
`gleam/option`, `gleam/order`, `gleam/pair`, `gleam/result`, `gleam/set`,
`gleam/string`, `gleam/string_tree`, `gleam/uri`.

Where concepts live:

- Lists, mapping, folding, grouping: `gleam/list`.
- Key/value maps: `gleam/dict` (`upsert`, `insert`, `get`, `merge`, `group`,
  `fold`, `delete`, `drop`, `keys`, `values`, `to_list`, `from_list`).
- Unique membership: `gleam/set`.
- Text: `gleam/string` (bare names such as `append`, `split`, `trim`, `replace`).
- Numbers: `gleam/int` (`parse`, `to_string`, `sum`, `clamp`, `divide`),
  `gleam/float` (`parse`, `to_string`, `round`, `ceiling`, `truncate`).
- Failure: `gleam/result` (`map`, `map_error`, `try`, `unwrap`, `flatten`, `all`).
- Absence: `gleam/option` (`map`, `unwrap`, `then`, `or`, `to_result`).
- Untrusted input, JSON-shaped data: `gleam/dynamic` and
  `gleam/dynamic/decode`; decode into a typed value, do not pattern match on
  `Dynamic` by hand.
- Bytes and performance-sensitive text: `gleam/bit_array`, `gleam/bytes_tree`.
- URLs: `gleam/uri`.

Known verified absence: `dict.update` does not exist in 1.0.5. The equivalent
is `dict.upsert(dict, key, fn(Option(v)) -> v)`.

## JSON and decoding

Models and old examples often use an older `gleam_json` API. Check the pinned
version before you write a call.

- `gleam_json` 3.1.0 has `json.parse(from: text, using: decoder)`, with a
  decoder from `gleam/dynamic/decode`. There is no `json.decode`, and `parse`
  does not take one argument.
- For a key that can be missing or `null`, write
  `decode.optional_field("k", None, decode.optional(inner))`. With
  `decode.map(inner, Some)` in its place, a `null` value fails to decode.
- A decoder ignores fields that it does not ask for. If extra fields must be
  refused, check them yourself, for example by comparing the size of a decoded
  `Dict`.
- When a tag selects a variant, return `decode.failure` for an unknown tag. A
  fallback `_ -> decode.success(...)` accepts any tag.
- `decode.dict` gives a `Dict`, so the key order of the JSON object is lost. If
  the output must match another program byte for byte, keep the order with a
  small external, for example to OTP `json:decode/3`.

## Web packages

- `wisp.json_response` sets `content-type: application/json; charset=utf-8` in
  `wisp` 2.2.2, although its doc comment says `application/json`. Assert the
  full value in tests.
- `mist` puts the query string in `request.query`, not in `request.path`.
- `uri.path_segments` resolves `.` and `..` but does not percent-decode, so
  `"/a%20b"` gives `["a%20b"]`. Decode a segment yourself before you compare it.
- A shipment does not run from the project directory. Read static files from
  `priv/` with `application.priv_directory("<app>")` (`gleam/erlang/application`),
  not from a relative path.

## PostgreSQL with `pog`

- `pog.transaction` on a pool has a limit of 5 seconds in `pog` 4.1.0 with `pgo`
  0.20.0. `pgo` then closes the connection, PostgreSQL releases the locks, and the
  next query gives `QueryTimeout`. `pog.timeout` does not change this limit. Do slow
  work, such as an HTTP request, before the transaction starts.
- `pog.default_config` opens 10 connections for each pool. Count the pools of all
  processes and tests against the connection limit of the server.

## Dependencies

- `gleam.toml` lists ranges; `manifest.toml` pins exact versions. The manifest
  is what the compiler uses; commit it.
- Add a dependency with `gleam add <package>` (or `gleam add --dev <package>`
  for test-only code). Hand-editing `gleam.toml` without running a build leaves
  the manifest stale.
- A package that `src/` imports must be in `[dependencies]`. Gleam 1.19.2
  refuses an import from a dev dependency ("App importing dev dependency"). It
  only warns about a package that comes in through another package ("not a
  direct dependency"). Treat that warning as an error and run `gleam add`.
- Dependency source appears under `build/packages/<package>/src/` after the
  first build. `gleam-api` reads exactly those files.
- Ecosystem packages that commonly matter: `gleeunit` (tests), `gleam_erlang`
  and `gleam_otp` (processes and supervision), `gleam_json`, `gleam_http`,
  `wisp` (web), `lustre` (frontend). Check the pinned version before using any
  of their APIs.
- `gleam_httpc` 5.1.0 opens a new connection for each request, because it sets
  `socket_opts` each time and OTP `httpc` then does not reuse a connection. Over
  TLS, each request also pays for a handshake. This is fine for a few calls. For
  many calls to one host, measure first. A small external to `httpc:request/4`
  without `socket_opts` reuses the connection. It loses the IPv6-then-IPv4
  fallback that the option gives.
- Adding a dependency is a product decision. Prefer the standard library and
  existing dependencies; explain why a new one is needed.
