# AGENTS.md

## Overview

`zevterm` is a minimal terminal emulator: one GPU-accelerated native window running a real shell on a PTY. Go
module `github.com/ernilambar/zevterm` (`go-gui` windowing, `go-term` emulation).

## Setup

Go 1.27.4+ (see `go.mod`) on macOS 15+ Apple silicon with Xcode Command Line Tools (`xcode-select --install`);
the Objective-C Metal backend requires cgo. darwin/arm64 only.

```bash
git clone git@github.com:ernilambar/zevterm.git
cd zevterm
go mod download
```

No env vars or secrets needed. Config `$XDG_CONFIG_HOME/zevterm/config.toml` (`config.go`; default
`~/.config/zevterm/config.toml`); state `$XDG_STATE_HOME/zevterm/state.toml` (`state.go`; default
`~/.local/state/zevterm/state.toml`); log `~/Library/Logs/zevterm.log` (`logfile.go`; truncated at launch past
1 MiB since GUI stderr goes nowhere).

## Commands

| Command                            | Purpose                                            |
| ---------------------------------- | -------------------------------------------------- |
| `go build -o zevterm .`            | Build the binary                                   |
| `go test ./...`                    | Run tests                                          |
| `go vet ./...`                     | Run static checks                                  |
| `gofmt -w .`                       | Format Go code                                     |
| `npx prettier@3 --write "**/*.md"` | Format Markdown                                    |
| `./zevterm`                        | Run the app (needs a graphical session)            |
| `./scripts/dev.sh [--release]`     | Install `/Applications/<name>.app` and relaunch    |
| `./scripts/bundle.sh`              | Build `dist/<name>-macos-arm64.zip` + `SHA256SUMS` |

`dev.sh` kills the running copy (its shell is lost), installs a `zevterm` CLI shim in `/usr/local/bin` when
writable, else `~/.local/bin` (override `ZEVTERM_BIN_DIR`), and forwards `VISUAL`/`EDITOR` (`open(1)` drops them).

## Conventions

- **Minimum macOS:** 15.0; `minos_darwin.go`, scripts and CI export `-mmacosx-version-min=15.0` in
  `CGO_CFLAGS`/`CGO_LDFLAGS` so every cgo object matches. `scripts/min-macos.sh` fixes buildapp's
  `LSMinimumSystemVersion` 11.0 and re-signs the bundle.
- Everything stays in `package main`; `main` wires the window to `term.Term`, and AppKit and libproc cgo live in `*_darwin.go`.
- **Shell:** `loginShell` tries `$SHELL`, then the OS login shell (`dscl`), else go-term's fallback; never
  `/bin/sh`. `terminal.shell` outranks `$SHELL` in `shellSpec`; `shellArgs` adds `-l` only for `loginShells`.
- **Config** is read, never written with values; `defaultConfig` holds built-ins and `launch` uses the loaded
  struct. Loading is forgiving: a missing file means defaults, a bad key or value logs and defaults (`applyKeys`
  decodes one at a time), a syntax error ignores the file. `terminal.shell` resolves by `exec.LookPath`, then
  `loginPATH` (`resolveShell`), else the login shell. `config_file` includes a relative base; a missing target,
  cycle or chain past `maxConfigIncludes` warns.
- **Settings** (`menu.go`) opens the config in `$VISUAL`, `$EDITOR`, else the system text editor (terminal editors
  count as unset), with the shell's PATH (`loginPATH` in `userpath.go`: one `-i -l -c` probe with `WaitDelay`);
  unresolvable commands (`commandResolves`) fall back. Off the main thread; tests replace `loginPATH`. A missing
  config is seeded with `configHeader` (comment only); existing files stay untouched. `installMenubar` +
  `moveMenuItemsIntoAppMenu` (cgo) move items above Quit, as go-gui's app menu takes no custom items and needs
  App mode (`gui.NewApp` + `backend.RunApp`).
- **Reload** (Cmd+Shift+,) re-runs `loadConfig` off the main thread and applies via `applyTermConfig` (`reload.go`);
  `configChanges` logs keys needing a restart. `window.confirm_on_quit` (off by default) shows `quitDialog` via
  `OnCloseRequest` while the shell is alive; a shell exiting on its own closes without a prompt.
- **Lifecycle:** `win.Maximize()` (a zoom, not fullscreen) runs in `OnInit`, live on reload via
  `Maximize()`/`Restore()`; startup failures log and close the window, never panic; `launch`'s `defer` closes
  `term.Term` and the PTY with the window. Comment non-obvious platform/lifecycle behavior; skip restating comments.
- **Identity:** `appinfo.toml` holds the app ID and display name, embedded by `main.go` and read by `cmd/buildapp`;
  `name` is the only display-name spelling, no version goes in the manifest, and `const version` in `main.go` is
  the sole version (the release tag must match it).
- **Icons** (`assets/`): `icon.svg` → `icon.png` 1024×1024, full-bleed and opaque (macOS 26 masks it; transparency
  gets a gray plate), made into `zevterm.icns` by `buildapp`; `icon-dock.svg` → `icon-dock.png` (pre-rounded,
  824px grid) is `WindowCfg.IconPNG` because the Dock draws it unmasked. Re-render both at 1024×1024; keep the names.
- **Theme:** `theme.name` matches go-term's corpus case-insensitively (`theme.go`), is passed as `Cfg.Themes[0]` so
  `COLORFGBG` agrees, and picks the chrome via `Theme.IsDark` (`chromeTheme`). Unknown names warn and fall back to
  `Default`. Never invent a palette; `zevterm themes` is the list.
- **State** is written, never read as settings. `watchDir` samples the shell's dir every 2s, writing only on
  change; `rememberDir` flushes it and must run before `tm.Close()`; `terminal.dir` pins the start dir and disables
  writes. It is the OSC 7 report (`cwdLocalPath`, local host only), else process cwd (`cwd_darwin.go`, libproc);
  writes atomic, 0600.
- **Installer:** `scripts/install.sh` is piped from `curl`, so it repeats the display name and archive name instead
  of reading `appinfo.toml`; it installs to `/Applications` else `~/Applications`, verifies `SHA256SUMS`, strips
  quarantine, and release CI syntax-checks it. Its `zevterm` CLI shim copies `dev.sh`'s; change both together.
- Dependencies go through `go.mod`/`go.sum`. **go-term** is unmodified upstream (`v0.20.0` in `go.mod`); no local
  patches, vendored copy, or update script.

## Changelog

`CHANGELOG.md` uses [flatlog](https://github.com/ernilambar/flatlog) via `npx --yes @nilambar/flatlog@3.4.0`; no
repo dependency, and no unreleased block at present. Headers are `## X.Y.Z - YYYY-MM-DD`, newest first; flat
bullets grouped `Added:` → `Changed:` → `Fixed:`. `validate 0.1.1` checks the topmost release matches
`const version`; `get-release-notes` prints its bullets. See flatlog's `CHANGELOG_GUIDE.md` for the full rules.

## Quality gate

All must exit 0 before work is complete; `gofmt -l .` must print nothing:

```bash
gofmt -l . && go vet ./... && go test ./... && bash -n scripts/*.sh && go build -o zevterm . && npx --yes @nilambar/flatlog@3.4.0 validate 0.1.1 && npx prettier@3 --check "**/*.md"
```

For UI/runtime changes, also run `./zevterm` and confirm the window opens and the shell responds.
