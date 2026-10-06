# Install

**Hosting** a jam is macOS and Linux — the host *is* tmux. Windows hosts through **WSL2**: install
claude-jam inside the distribution and run it there, where tmux and `claude` both live. A native
Windows host was investigated and dropped (nothing reattaches to a running ConPTY, so the host's
own operator would be the one person stuck on the slow proxied path).

Hosting from Windows has a page of its own — [Windows (WSL2) Host](Windows-WSL2-Host) — covering
the setup, the one hard rule about where the jam's state directory may live, `C:\` and `\\wsl$`
paths, and who can actually reach a jam inside a NAT'd VM. **Nobody on this project has a Windows
machine**, so read the honesty note at the top of it first.

**Joining** is macOS, Linux, and — since v0.32 W1 — **Windows, natively**: node ≥ 22 and Windows
Terminal, no WSL and no tmux. Read
[The Windows client, honestly](#the-windows-client-honestly) before you rely on it: a **WSL2**
client has now been run end to end on real Windows (2026-09-02), and the **native** Windows client
still has not.

## Prerequisites

**Required to HOST.** A guest needs only the first row:

| what | why | check |
| --- | --- | --- |
| **node ≥ 22** | the daemon and both clients — the only thing a guest needs | `node --version` |
| **tmux** | the host's session *is* a tmux session | `tmux -V` |
| **claude** on PATH | the actual Claude Code CLI | `claude --version` |

**Optional**, each unlocking one thing:

| what | unlocks | without it |
| --- | --- | --- |
| `ttyd` | `--view`, the read-only browser view | the flag refuses at startup, with the reason |
| `cloudflared` | `--tunnel` | the flag refuses at startup, with the reason |
| `tailscale` | `--funnel` (and the join block leads with your tailnet address, LAN underneath) | the flag refuses; only LAN addresses are printed |
| `git` | `/diff` | `/diff` says the cwd is not a git repository; `/files` still works |
| `pngpaste` | `/paste` is faster | macOS falls back to `osascript`, which is built in |

A guest needs **node, tmux is not required for them**, and the `claude` CLI is not required
either — a guest only runs the client. On Windows a guest also needs **Windows Terminal**.

## npm (any platform, and the only Windows path)

Published on npm:

```sh
npm i -g @roypadina/claude-jam
```

A local tarball installs the identical package, from the same `files` list, through the same `bin`
shim — useful if you want a checkout rather than a release:

```sh
git clone https://github.com/roypadina/claude-jam && cd claude-jam
npm install && npm pack        # → roypadina-claude-jam-<version>.tgz
npm i -g ./roypadina-claude-jam-<version>.tgz
```

The same package Homebrew ships, and it installs the same two commands. It needs node ≥ 22 and
nothing else — no tmux and no `claude` are required to *join* a jam.

Upgrading is `npm i -g @roypadina/claude-jam@latest`, uninstalling
`npm rm -g @roypadina/claude-jam`. The **command** is still `claude-jam` either way — the scope
is only how npm names the package.

## The Windows client, honestly

**A jam has been joined from Windows — through WSL2, on 2026-09-02. The NATIVE Windows client
still has not been run by anyone.** Keep the two apart; they are different code paths.

What the WSL2 run proved on a real machine: knock and token admission, the live mirror, F2, the
scrollback keys, `[Name]:` attribution arriving at the host's real pane, `/c` staying out of that
pane entirely, reconnect-and-re-knock after a daemon restart, `check-wsl.mjs` all-pass including
the DrvFs `0777` state-dir refusal on a real Windows drive, and the toast and sound processes
actually spawning. Four bugs came out of it and are fixed in 0.24.2.

What is still unproven: the native client (Git Bash has never opened one, so whether node even
gets a tty in mintty is unmeasured), `--tunnel` from Windows, invite links from a real remote
guest, and whether a toast is **seen** or a sound **heard** — those last two need a human in the
room, and "PowerShell spawned and exited 0" is a smaller claim. Every Windows decision is still a
pure function asserted on a `windows-latest` runner on every push.

```powershell
npm i -g @roypadina/claude-jam
claude-jam --version
claude-jam join <invite-link>
```

- **Windows Terminal is required.** It ships with Windows 11 and is a free Microsoft Store install
  on Windows 10. The legacy `cmd.exe` console is refused by name, with the reason, rather than
  painting escape codes at you — it has no alternate screen buffer and no ANSI by default. Git
  Bash (mintty), ConEmu with ANSI on, and the VS Code terminal work too. `JAM_ASSUME_ANSI=1`
  skips the check if you are certain.
- **Client only.** `claude-jam host`, the launcher menu, `sessions`, `invite`, `find`, `end` and
  `clean` all refuse with the WSL2 route; `claude-jam` with no arguments prints that instead of
  a menu.
- **No F3.** It attaches tmux on the machine running it, and that machine is the host's. F2 (the
  live view), `/answer`, `/send`, `/paste`, `/export`, `/c`, `/ping` all work.
- **Shift+Enter needs one line of config**, because Windows Terminal sends a plain Enter for it.
  End a line with `\`, or add to the `actions` array in WT's `settings.json`:
  ```json
  { "command": { "action": "sendInput", "input": "\\u001b[13;2u" }, "keys": "shift+enter" }
  ```
- **No `0600`.** Private files get an NTFS ACL granting only your account
  (`icacls /inheritance:r /grant:r <you>:F`) — the equivalent, not the same thing.

If you try it, please report what happened, including what looked wrong. That is the only way any
of this becomes verified. The per-capability table lives in the repo at `docs/COMPATIBILITY.md`.

## Homebrew

```sh
brew install roypadina/tap/claude-jam
```

That installs two commands: **`claude-jam`** (the real one) and **`jam`** (a deprecated alias
of it, kept so anything you already typed still works). Nothing in the tool prints `jam`.

Upgrading:

```sh
brew update && brew upgrade claude-jam
```

## From source

```sh
git clone https://github.com/roypadina/claude-jam
cd claude-jam
npm install
./claude-jam --help
```

There is no build step. `npm install` pulls five runtime dependencies (`ws`, `ink`, `react`,
`@inkjs/ui` and `ink-text-input`) and nothing else. Run it as `./claude-jam …` from the
checkout, or `npm link` to put both commands on your PATH.

## Verify

```sh
claude-jam --version      # prints claude-jam <version> — which build is on PATH
claude-jam --help
```

`--version` is worth knowing about before you need it: a machine can easily carry a global npm
install *and* a clone, and every bug report starts with which one answered.

Expected: a usage block whose first line is

```
usage: claude-jam                  (no arguments) the launcher menu: host, join,
```

and which lists `claude-jam host`, `join`, `invite`, `invites`, `sessions`, `ls`, `end`, `kill`,
`clean` and `remote`. It should **never** print a bare `jam` command — that is a lint in the
test suite.

```sh
claude-jam sessions
```

Expected on a machine with no jam running:

```
no jams — `claude-jam host` starts one, and this list only ever shows claude-jam's own sessions
```

That command is read-only and safe to run at any time; it enumerates only claude-jam's own
state directories (`$TMPDIR/claude-jam-<port>`), never `tmux list-sessions`.

The alias, if you want to confirm it:

```sh
jam --help      # same output — it execs claude-jam
```

## What it writes on your machine

| path | what | when it goes |
| --- | --- | --- |
| `$TMPDIR/claude-jam-<port>/` | the state dir, mode 0700: `session.json`, `token.json`, `roster.json`, the generated `settings.json`, `system-prompt.txt`, the outbox | when the jam ends, or `claude-jam clean` |
| `~/.config/claude-jam/history` | your own last 50 submissions per client (mode 0600) | never automatically — delete it yourself |
| `<cwd>/jam-uploads/` | files guests uploaded (host side) | never automatically |
| `./jam-downloads/` | files you took with `/get` (guest side) | never automatically |
| `./jam-session-<id>.jsonl` | a transcript you took with `/export` | never automatically |

`$XDG_CONFIG_HOME` is honoured for the history file when it is set to an absolute path.

On **Windows** those paths are `%TEMP%\claude-jam-<port>\` and
`%APPDATA%\claude-jam\history`. There are no mode bits there: the same files get an NTFS **ACL**
granting only the current user (`icacls /inheritance:r /grant:r <you>:F`, and `(OI)(CI)` on the
directory so what is created inside it inherits the single entry). That is the equivalent of
`0700`/`0600`, not the same mechanism, and it is worth knowing which one you are relying on.

Nothing global is touched: the Claude Code hooks live in a generated `settings.json` passed with
`--settings`, and the tmux key binding lives on claude-jam's **own** tmux server (socket
`claude-jam-<port>`), not yours.

## Next

- [Hosting a Jam](Hosting-a-Jam) · [Joining a Jam](Joining-a-Jam)
- Installing this from inside an agent: [Agent-Install](Agent-Install)
