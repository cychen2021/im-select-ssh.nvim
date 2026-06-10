# Code Review Guidelines - Checkpoint 260610

## Purpose
These guidelines help you systematically review code for quality, consistency,
and adherence to project conventions. This is a polyglot project (Rust + C# +
Lua) communicating over a hand-mirrored binary protocol, so the review pays
special attention to cross-language contract consistency and the networked /
process-spawning trust boundaries.

## Review Priorities

### Priority 1: Cross-language protocol consistency
**Why:** `Request {command, pin}` and `Response {success, error}` are defined
independently in `server/src/main.rs`, `client/Program.cs`, and assumed by
`lua/im-select-ssh/init.lua`. A field-name or framing mismatch breaks the
system silently.
**Focus on:** `server/src/main.rs` (`Request`/`Response`, `write_frame`/
`read_frame`), `client/Program.cs` (`Request`/`Response`, `ReadFrame`/
`WriteFrame`, `MaxFrameBytes`).
**Check for:** identical field names (MsgPack named maps / `[Key(...)]`),
identical framing (4-byte big-endian length prefix), matching frame caps
(both 64 KiB), and that C#'s `WriteInt32BigEndian` vs Rust's `to_be_bytes`
agree on signedness for the length field.

### Priority 2: Trust boundaries — network + process spawn
**Why:** The C# client listens on a TCP port (reachable through the reverse
tunnel) and spawns `im-select.exe` with attacker-influenceable input. The PIN
is the only auth.
**Focus on:** `client/Program.cs` `HandleRequest`, `ImSelectRunner.SetIme`
(passes `imeCode`/`savedIme` as a process argument), `Main` arg parsing.
**Check for:** PIN compared before any side effect (it is — line 113); the
restored `savedIme` value is one the client itself produced (not raw attacker
input); unknown-command name is truncated before echoing (it is — line 131);
process timeouts and `Kill()` on timeout; no shell interpolation
(`UseShellExecute = false` — confirm).

### Priority 3: PIN generation and tunnel lifecycle (Lua)
**Why:** `generate_pin` in `lua/im-select-ssh/init.lua` is the auth secret;
weak generation undermines Priority 2. The tunnel job lifecycle must not leak
processes.
**Focus on:** `lua/im-select-ssh/init.lua` `generate_pin`,
`lua/im-select-ssh/tunnel.lua` `start`/`stop`.
**Check for:** the `uv.random` primary path is preferred; the `math.random`
fallback seed is non-trivial; `tunnel.stop()` is called before re-start and on
`VimLeavePre`; `on_exit` only nils `job_id` when the exited job is the current
one (it guards this — line 33).

## Code Quality Checklist

### Rust — `server/src/main.rs`
- [ ] `write_frame`/`read_frame` length handling is symmetric with the C# side
- [ ] `MAX_RESPONSE_BYTES` (64 KiB) matches C# `MaxFrameBytes`
- [ ] `u32::try_from` on payload length guards the cast (it does)
- [ ] No `unwrap()`/`expect()` in non-test code paths (`send_request`, `main`,
      framing fns return `Result`) — confirm none crept in
- [ ] Error strings carry context (`connect:`, `read response length:` etc.)
- [ ] `main` exit codes: nonzero on both protocol error and server-side failure
- [ ] `edition = "2024"` features used are intentional

### C# — `client/Program.cs`
- [ ] `ReadFrame` rejects zero-length and oversized frames (it does — line 90)
- [ ] `MessagePackSecurity.UntrustedData` applied to all deserialization
- [ ] `HandleClient` disposes the `TcpClient` (`using`) and sets read/write
      timeouts
- [ ] Accept loop handles `SocketException`/`ObjectDisposedException` only when
      cancellation requested — no swallowed errors otherwise
- [ ] `Main` arg parser: every flag requires a value, port range-checked
      (1–65535), missing port/pin prints usage and exits nonzero
- [ ] `ImSelectRunner` reads stdout/stderr before/around `WaitForExit` without
      deadlocking on full pipe buffers (review the read-then-wait ordering in
      `GetCurrentIme` lines 44–46 — potential deadlock if output is large)
- [ ] `savedIme` is `ref`-threaded correctly and only mutated on success path

### Lua — `lua/im-select-ssh/`
- [ ] `init.lua` `generate_pin`: `uv.random` path validated (4 bytes, string),
      fallback seed construction is sane (review the `tostring(...):sub(-6)`
      expression on line 20 — confirm operator precedence does what's intended)
- [ ] `init.lua` autocommands use `jobstart` with arg lists (no shell string
      interpolation of the PIN)
- [ ] `config.lua` `apply` deep-merges over defaults; `M.current` reset semantics
- [ ] `tunnel.lua` builds the `ssh -R` command with hardened options
      (`ExitOnForwardFailure`, `BatchMode`, `StrictHostKeyChecking`)
- [ ] `tunnel.lua` host derivation from `$SSH_CLIENT` handles the unset case
      with a clear notify
- [ ] `plugin/im-select-ssh.lua` autoload guard does not call `setup()` itself

## Convention Compliance
- [ ] Commit messages follow `.vscode/commit.instructions.md` (capitalized
      verb headline <10 words, bullet body, backticked `code`/`paths`)
- [ ] Scratch files prefixed `x_` or under `tmp/` (both gitignored)
- [ ] `.claude/skills/` submodule untouched unless intended

## Review Process
1. Read `status-quo.md` to understand scope.
2. Run automated checks:
   ```bash
   cd server && cargo build && cargo test && cargo clippy && cargo fmt --check
   cd ../client && dotnet build && dotnet test
   luajit tests/test_lua_shim.lua   # or: lua tests/test_lua_shim.lua
   ```
3. Do the Priority 1 cross-language protocol diff first.
4. Walk the per-language checklists.
5. Document findings; create a fix list.

## Common Code Quality Issues
- Protocol field-name / framing drift between Rust and C#
- Process-pipe deadlock from read-to-end before `WaitForExit` (C# runner)
- Weak or precedence-buggy PIN fallback in `generate_pin`
- Leaked SSH tunnel jobs if `stop()`/`VimLeavePre` path regresses
- `unwrap()` leaking from test code into the real `send_request`/`main` paths

## Red Flags
- Tests failing in any of the three suites
- `cargo clippy` errors (not just warnings)
- Any side effect (IME change) happening before the PIN check
- Shell-string construction with the PIN or IME code interpolated
- Frame caps diverging between client and server

## Notes
- This is a small, security-sensitive surface — favor correctness of the
  trust boundary over stylistic nits.
- When in doubt, check `CLAUDE.md` conventions.
