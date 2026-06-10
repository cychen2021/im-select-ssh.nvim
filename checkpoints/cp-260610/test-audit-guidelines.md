# Test Audit Guidelines - Checkpoint 260610

## Purpose
Audit the **correctness of the tests themselves**, not the code they cover.
This project's tests were added in a single commit (`865d879`) across all three
languages, and several deliberately avoid the real side effects
(`im-select.exe`, a real Neovim, a real SSH tunnel). That is the right call —
but it means a green suite proves less than it appears to. This audit asks: of
the tests that exist, which would actually fail if the protocol or logic
regressed?

Coverage expansion is **out of scope** — note gaps, don't fill them here.

## Audit Priorities

### Priority 1: Rust framing/protocol tests — `server/src/main.rs` (#[cfg(test)]) and `server/tests/cli.rs`
**Why:** These are the cross-language contract's only automated guard. Each
test hand-rolls a fake TCP "server" (the real counterpart is the C# client),
so the test's fake must faithfully reproduce the C# wire behavior or the test
guards a fiction.
**Focus on:** `server/src/main.rs` tests `framing_roundtrip_over_tcp`,
`framing_rejects_oversize_response`, `framing_exact_max_size_accepted`,
`server_drops_connection_before_response`; `server/tests/cli.rs`
`save_and_switch_success`, `server_error_causes_nonzero_exit`, `pin_via_env_var`.
**Audit for:** fake-server framing matching production (4-byte BE length +
`to_vec_named`), assertions on the actual SUT (`send_request` / the built
binary) not on the fake.

### Priority 2: C# `HandleRequest` / `HandleClient` tests
**Why:** `HandleRequest` is the real auth + dispatch logic. The tests pass
`"im-select.exe"` as the binary path — on the test host (Linux/CI) that path
does not exist, so any test that reaches `ImSelectRunner` would hit the catch
path. Confirm which tests genuinely avoid the runner vs. which silently pass
through the error branch.
**Focus on:** `client/ImSelectClient.Tests/HandleRequestTests.cs`,
`client/ImSelectClient.Tests/IntegrationTests.cs`.
**Audit for:** the `save_and_switch` *success* path is never asserted as a
success (it can't be, without `im-select.exe`); make sure no test claims to
test success while actually exercising the failure branch.

### Priority 3: Lua shim tests — `tests/test_lua_shim.lua`
**Why:** The entire `vim` global is mocked. The risk is that the mock records
calls and the test asserts the mock recorded them — a tautology that would pass
even if the plugin logic were wrong.
**Focus on:** PIN-generation tests, autocommand-registration tests, tunnel
start/stop tests.
**Audit for:** assertions on *plugin behavior* (correct args passed to
`jobstart`, correct autocmd events) rather than merely "a job was started".

## Vibe-Code Test Anti-Patterns

### Mocked-out SUT
- [ ] Rust: the SUT (`send_request` and the compiled binary) is the real thing;
      only the *peer* socket is faked — confirm no test replaces `send_request`.
- [ ] C#: `Program.HandleRequest` / `Program.HandleClient` are called directly,
      not mocked — confirm (they are `internal` + `InternalsVisibleTo`).
- [ ] Lua: the plugin modules under `lua/im-select-ssh/` are `require`d fresh
      each test (`package.loaded[...] = nil`), not stubbed.

### Circular / tautological mocks
- [ ] Rust framing tests: the fake server writes a frame the test then reads —
      verify the assertion checks `send_request`'s *parse* result, not just that
      bytes round-tripped through the test's own encoder.
- [ ] Lua: a test that configures the `vim` mock to return job-id `N` and then
      asserts job-id `N` was stored proves nothing — flag any such loop.
- [ ] C# `SerializationTests`: serialize-then-deserialize-then-assert-equal is
      a genuine round-trip of the MessagePack contract (acceptable), but confirm
      it asserts the decoded field *values*, not just non-null.

### Assertion-free smoke tests
- [ ] Every C# `[Fact]` has a meaningful `Assert` beyond `NotNull` on a value
      that can't be null. `HandleRequestTests.SaveAndSwitch_WhenImSelectFails_*`
      asserts `Success == false` + `Error != null` — confirm that's the real
      regression guard, not just "didn't throw".
- [ ] Rust `request_with_empty_fields` / `request_restore_roundtrip` assert
      decoded field values (they do) — not just "decoding succeeded".

### Over-mocking the boundary
- [ ] C#: `ImSelectRunner` shells out to a real process; the tests mock it by
      *path substitution* (`/nonexistent/binary`, `"im-select.exe"`) rather than
      a fake — note this means the *success* path of `GetCurrentIme`/`SetIme` is
      entirely untested. This is a documented gap, not a bug, but record it.
- [ ] Lua: `vim.fn.jobstart` is mocked at the boundary (good). Confirm the mock
      doesn't also reimplement plugin logic.

### Frozen-in-amber expectations
- [ ] Hardcoded `1033` (default IME), port literals, command strings
      (`save_and_switch`, `restore`), and the 64 KiB cap in tests match the
      current production constants in `server/src/main.rs` and
      `client/Program.cs`.
- [ ] `framing_exact_max_size_accepted` sends exactly `MAX_RESPONSE_BYTES` of
      `0xc0` and expects a *deserialize* failure — confirm the intent (frame
      accepted, payload invalid) still holds if the cap changes.

### Setup-driven false positives
- [ ] Lua `reset_mock` clears `package.loaded` and the recorded-call tables —
      confirm it doesn't pre-seed the answer (e.g. a default PIN) the test then
      "discovers".

### Error-path coverage that doesn't actually exercise the error
- [ ] `server_drops_connection_before_response` asserts the error *contains*
      `"read response length"` — confirm that's where the real `send_request`
      fails, not an earlier short-circuit.
- [ ] C# `FrameProtocolTests.ReadFrame_ZeroLength_*` / `_OversizedLength_*`
      assert `ProtocolViolationException` is thrown at the right guard
      (line 90), not swallowed elsewhere.
- [ ] `connection_refused_exits_nonzero` (cli.rs) binds-then-drops a listener to
      get a dead port — confirm this reliably yields connection-refused and not
      an occasional bind reuse.

### Async / threading / subprocess hazards
- [ ] Every Rust framing test `join()`s its server thread (they do) — no
      fire-and-forget that could mask a panic in the fake server.
- [ ] Every C# integration test `await`s `serverTask` and `listener.Stop()`s
      (they do) — confirm no test leaks a listening socket between tests.
- [ ] `pin_via_env_var` sets `IM_SELECT_PIN` on the *child process* env, not the
      test-process global env (it uses `.env(...)` on `Command`) — confirm, so
      it can't leak into sibling tests.

### Test isolation
- [ ] No Rust/C# test depends on a fixed port — all bind `:0` and read back the
      assigned port (they do). Confirm none hardcode `9876`.
- [ ] C# tests sharing a `savedIme` across a sequential-clients loop
      (`FullRoundtrip_MultipleSequentialClients`) reset state appropriately per
      run.
- [ ] Lua tests fully reset module + mock state between cases via `reset_mock`.

## Module-Specific Audit

### server/src/main.rs (#[cfg(test)] mod tests)
- [ ] `framing_roundtrip_over_tcp`: fake server decodes the request and asserts
      `command`/`pin` — would catch a serialize regression in `send_request`.
- [ ] `framing_rejects_oversize_response`: server writes only a length header
      (no body) claiming `> MAX` — confirm the SUT rejects on length, not on the
      missing body (i.e. the cap check fires first).
- [ ] `response_success_without_error_field`: builds a map missing `error` —
      guards `#[serde(default)]` on `Response::error`. Confirm.

### server/tests/cli.rs
- [ ] These drive the *real compiled binary* via `CARGO_BIN_EXE_*` — the
      strongest tests in the suite. Confirm `save_and_switch_success` asserts
      `out.status.success()` AND the server-side received the right command/pin.
- [ ] `server_error_causes_nonzero_exit` asserts stderr contains `"bad pin"` —
      confirm that string actually originates from the SUT's error formatting.

### client/ImSelectClient.Tests/HandleRequestTests.cs
- [ ] `InvalidPin_DoesNotModifySavedIme`: asserts `savedIme` unchanged after a
      bad PIN — a genuine guard that the PIN check precedes side effects. Keep.
- [ ] `UnknownCommand_TruncatesLongCommandName`: asserts the 100-char command is
      not echoed in full — guards the line-131 truncation. Keep.

### client/ImSelectClient.Tests/IntegrationTests.cs
- [ ] All four tests use paths/commands that never reach `ImSelectRunner`
      (invalid pin, unknown command, restore-with-null) — confirm none claims to
      cover the IME-switch success path.

### tests/test_lua_shim.lua
- [ ] PIN tests assert format (`%06d`, 6 digits) and that `uv.random` is
      preferred — not just "a pin exists".
- [ ] Autocommand tests assert the *event names* (`InsertLeave`/`InsertEnter`/
      `VimLeavePre`) and the *jobstart argv* (binary, subcommand, `--port`,
      `--pin`) — flag any test that only counts autocmds.
- [ ] Tunnel tests assert `stop()` calls `jobstop` with the stored job id and
      that `start()` calls `stop()` first.

## Cross-Cutting Checks
- [ ] No skipped/`xfail`/`[Fact(Skip=...)]` tests have gone silently dead.
- [ ] No commented-out or `if false then` test bodies.
- [ ] Test names describe behavior, not implementation.
- [ ] The success path of `ImSelectRunner.GetCurrentIme`/`SetIme` is genuinely
      untested — record as a coverage gap (needs a fake `im-select` script or a
      seam), do NOT fix here.

## Audit Process
1. Open `server/tests/cli.rs` and `server/src/main.rs` side by side with the
   production framing fns. Mutation-check: break `to_be_bytes` → `to_le_bytes`
   in `write_frame`; does any test go red?
2. For each C# `HandleRequest` test, ask: if I deleted the PIN check, would this
   fail? (`InvalidPin_*` should; the others won't — that's fine.)
3. For the Lua suite, mutation-check: swap `save_and_switch`/`restore` in the
   InsertLeave/InsertEnter callbacks — does an autocmd test catch it?
4. Run the cross-cutting checks across all three suites.
5. Bucket findings: Delete / Rewrite / Keep.

## Deliverable
A list of tests in three buckets:
- **Delete:** asserts nothing useful.
- **Rewrite:** covers worthwhile behavior but does it wrong (tautology, wrong
  branch, missing assertion).
- **Keep:** would catch a regression.

Plus a separate **coverage-gap note** (not for this pass): real `im-select.exe`
success path, C# `Main` arg parser, the Lua `generate_pin` `math.random`
fallback branch.

## Notes
- A failing audit is good news — it means a test was lying.
- The path-substitution mocking of `ImSelectRunner` is a legitimate technique
  here, not an anti-pattern; the anti-pattern would be *claiming* it tests the
  success path.
- When deleting a test, name the anti-pattern in the commit message.
