# Documentation Review Guidelines - Checkpoint 260610

## Purpose
These guidelines help you systematically review documentation for accuracy,
completeness, and alignment with the current codebase state. This project has
no `docs/` tree; the documentation surface is `README.md`, `CLAUDE.md`, and
inline comments / rustdoc / XML-doc.

## Review Priorities

### Priority 1: Wire-protocol accuracy across three languages
**Why:** The Request/Response MsgPack contract is hand-mirrored in Rust
(`server/src/main.rs`), C# (`client/Program.cs`), and exercised by Lua. There
is no single source of truth, so docs are the only place the protocol is
described in one spot — and any drift is invisible until runtime.
**Focus on:** `README.md` communication-flow section, `CLAUDE.md`
"Communication Flow".
**Check for:** length-prefix framing (4-byte big-endian `u32`), 64 KiB frame
cap, named-map field names (`command`, `pin`, `success`, `error`), and the
two command strings (`save_and_switch`, `restore`) being described exactly as
the code uses them.

### Priority 2: Setup / installation instructions are runnable
**Why:** A user following `README.md` on a fresh machine is the primary
audience; broken setup steps make the whole tool unusable.
**Focus on:** `README.md` setup/usage sections, `build.py` invocation.
**Check for:** correct build commands (`cargo build`, `dotnet build`,
`python build.py`), the `dist/server-plugin/` output path, the
`IM_SELECT_PIN` env var, and the SSH reverse-tunnel prerequisites
(`$SSH_CLIENT` or `client_host`, `StrictHostKeyChecking=yes`).

### Priority 3: Config option documentation matches `config.lua`
**Why:** `lua/im-select-ssh/config.lua` defines the user-facing API surface
(`server_bin`, `tunnel_port`, `default_ime`, `client_host`, `pin`).
**Focus on:** `README.md` configuration / `setup()` usage.
**Check for:** every default in `config.lua` documented with its real default
value (`server_bin = "im-select-server"`, `tunnel_port = 9876`,
`default_ime = "1033"`), and that `client_host`/`pin` being optional/auto is
explained.

## Documentation Checklist

### README.md
- [ ] Three-component architecture description matches `CLAUDE.md` and code
- [ ] Communication-flow diagram lists the actual commands and direction
      (InsertLeave → save_and_switch; InsertEnter → restore)
- [ ] Build instructions for all three components are present and correct
- [ ] `build.py` usage (profile flag, `dist/server-plugin/` output) is current
- [ ] `setup()` example uses real option names from `lua/im-select-ssh/config.lua`
- [ ] PIN handling documented: auto-generated if unset, `IM_SELECT_PIN` env var
- [ ] SSH tunnel requirements documented (`$SSH_CLIENT`, `client_host`,
      `StrictHostKeyChecking=yes` implications)
- [ ] `im-select.exe` dependency and language code `1033` = en-US explained
- [ ] Internal links / section anchors resolve

### CLAUDE.md
- [ ] Project-structure tree matches actual files (note: `build.py` exists at
      repo root and is NOT in the structure tree — flag this gap)
- [ ] Build commands stanza matches real commands (`cargo test`, `dotnet test`)
- [ ] Communication-flow section matches the wire protocol in code
- [ ] Commit-convention reference (`.vscode/commit.instructions.md`) is accurate
- [ ] Conventions (`x_`/`tmp/` scratch, `.claude/skills/` submodule) hold

### Inline / code-level docs
- [ ] Rust public-ish items in `server/src/main.rs` (frame fns, `send_request`)
      — comments match behavior (timeouts, caps)
- [ ] C# `Program.cs` — `HandleRequest` command dispatch comments, if any,
      match the switch arms
- [ ] Lua module comments in `lua/im-select-ssh/*.lua` describe current setup

## Review Process
1. Read `status-quo.md` to understand the current state.
2. Start with Priority 1 (protocol) — open all three implementations side by
   side and confirm docs describe what they actually do.
3. Walk the README checklist top to bottom, verifying each claim against code.
4. Note issues; fix small ones inline, batch larger ones.

## Common Documentation Issues
- Protocol description drifting from one of the three implementations
- `build.py` missing from `CLAUDE.md` project structure
- Default config values in docs not matching `config.lua`
- Setup steps assuming tools/paths not stated as prerequisites
- en-US code `1033` mentioned without explaining it is Windows-specific

## Notes
- Accuracy over completeness — a wrong protocol description is worse than none.
- When in doubt, verify against actual code in all three languages.
