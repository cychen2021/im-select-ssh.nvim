# Codebase Status Quo - 260610

## Overview
**im-select-ssh.nvim** is a three-component system that auto-switches the IME
for Neovim running on a remote SSH host. All three components are implemented,
tested, and documented. The project is in a clean, post-initial-implementation
state on `main` with no uncommitted changes.

**Version:** server crate `im-select-server` 0.1.0 (Cargo.toml). The Lua plugin
and C# client carry no independent version string.

## Architecture
- **Server-side Rust CLI** (`server/src/main.rs`, 462 lines): `clap`-driven CLI
  with two subcommands (`save_and_switch`, `restore`). Connects to a loopback
  TCP port, sends a length-prefixed MsgPack `Request {command, pin}`, reads a
  `Response {success, error}`. Timeouts: 5s connect, 10s I/O. Frame cap 64 KiB.
- **C# client** (`client/Program.cs`, 280 lines): `TcpListener` on
  `127.0.0.1:<port>`, single-threaded sequential accept loop. `HandleRequest`
  validates PIN, dispatches to `ImSelectRunner.GetCurrentIme` / `SetIme` which
  shell out to `im-select.exe` (5s process timeout). Frame cap 64 KiB.
- **Lua plugin** (`lua/im-select-ssh/`): `init.lua` (setup + autocommands +
  PIN generation), `config.lua` (defaults), `tunnel.lua` (SSH `-R` reverse
  tunnel lifecycle). `plugin/im-select-ssh.lua` is a 6-line autoload guard.
- **Build orchestration**: `build.py` builds Rust, publishes C#, bundles Lua
  into `dist/server-plugin/`.

## Features
- Implemented: full round-trip flow (InsertLeave → save+switch to en-US;
  InsertEnter → restore), PIN authentication, reverse SSH tunnel auto-setup,
  configurable IME code / port / server binary, env-var PIN
  (`IM_SELECT_PIN`), oversized-frame rejection, process timeouts.
- In progress: none (no active feature branch).
- Planned: none recorded in code/TODOs.

## Code Quality
- Test count: Rust 21 (14 unit in `server/src/main.rs` + 7 integration in
  `server/tests/cli.rs`); C# 21 across 4 files; Lua 35 in
  `tests/test_lua_shim.lua`. ~77 tests total.
- Coverage gaps: `ImSelectRunner` (real `im-select.exe` invocation) is only
  exercised via the failure path (nonexistent binary); the C# `Main` arg
  parser and accept loop are untested; Lua `generate_pin` fallback branch.
- Technical debt: no shared protocol schema (Request/Response is hand-mirrored
  in three languages); no `clippy`/`fmt` gate recorded; `tunnel.lua`
  `StrictHostKeyChecking=yes` may surprise first-time users.

## Documentation
- Up-to-date: `README.md` (architecture, setup, usage, ~134 lines), `CLAUDE.md`
  (project structure, build commands, conventions).
- Documentation gaps: no per-language API/protocol doc; the MsgPack wire format
  (length-prefix + named-map fields) is documented only implicitly in code.

## Dependencies
- Rust: `serde` 1 (derive), `rmp-serde` 1, `clap` 4 (derive, env).
- C#: `MessagePack` 3.1.4, target `net10.0`.
- Lua: none (uses `vim.uv`/`vim.fn`/`vim.api`).

## Git State
- Current branch: `main` (up to date with `origin/main`).
- Recent commits: `febce36` update skills; `865d879` add tests for all three
  components; `8f0bc55` add README; `4d24b43` group build outputs under
  `dist/server-plugin`; merges of `feature/build-script`,
  `feature/client-csharp-impl`, `feature/server-rust-impl`, `feature/lua-shim`.
- Uncommitted changes: none (working tree clean).
- `.claude/skills/` is a git submodule (`claude-skills`).
