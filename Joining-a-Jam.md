# Joining a Jam

You need **node ≥ 22** and claude-jam ([Install](Install)). You do **not** need tmux, and you do
not need Claude Code — the session runs on the host's machine.

## Three ways in

```sh
# an invite link — the whole command. No name to type, no token, no approval to wait for.
claude-jam join cjam1_eyJ2IjoxLCJqYW0iOiJhYmMx…

# the host runs knock-only: you connect, then wait to be accepted
claude-jam join ws://<host-ip>:7777 --name Dana

# the host handed you a shared token: straight in
claude-jam join ws://<host-ip>:7777 --name Dana --token abc123…
```

A knock shows `waiting for host approval…` and expires after **2 minutes**. A link that is
expired, revoked, used up, or whose name is already connected says so out loud and then falls
through to a knock — you are never silently rejected.

| flag | what it does |
| --- | --- |
| `--name <X>` | who you are. 1–24 characters of letters, digits, space, `_` or `-`. Two live participants can never share a name |
| `--token <v>` | the shared token, when the host uses one |
| `--basic` | the plain readline client: transcript only, no live view, no F2/F3, no command list. Chosen automatically when stdin is not a tty |
| `--host` | a label the host's own client passes; it decides what is rendered, never what is allowed |

## What you land on

The host's **real Claude Code screen**, streamed live, plus the backlog of what happened before
you arrived — up to the host's `--replay` events, with a
`── history above · live from here ──` divider under it.

Two views, and **F2** swaps between them (`/mirror` does the same):

- **live TUI** — the host's actual screen, at up to 25 frames a second while something is moving.
- **transcript** — the full history: every message, every reply, tool calls and results.

A plain line goes to the agent as `[Dana]: …`. Attribution is symmetric — the host is a `[Name]`
too. Typing `/` raises a dim list of claude-jam's own commands.

**Multi-line input:** `Shift+Enter` (kitty/CSI-u terminals), `Option/Alt+Enter`, or a trailing
`\` — the last one works everywhere.

**`↑` / `↓`** recall your own last 50 submissions. They are yours, per client, kept in
`~/.config/claude-jam/history` (mode 0600), and they survive a restart.

## Commands anyone can run

| command | effect |
| --- | --- |
| *(a plain line)* | goes to claude as `[Name]: …` |
| `/c <text>` | human-only chat. The agent never sees it, and never claims to have |
| `/who` | the roster |
| `/help` | reprint the onboarding block |
| `/menu` | the live control panel — a guest's `/menu` lists exactly what a guest may do |
| `/mirror`, **F2** | swap live TUI ⇄ transcript |
| `/tools`, `/tools on\|off` | reprint the last turn's full tool log · stop or resume collapsing tool lines |
| `/files` | every path this session read, wrote or edited — newest first |
| `/diff [path]` | `git diff --stat` of the host's working tree, or the real hunks for one path |
| `/answer`, `/answer <n>` | show what claude is asking · answer it |
| `/answer <q> <n>` | one question of a multi-question form — only the one on screen |
| `/outbox`, `/retry` | what was kept when a message could not be confirmed · send the newest again |
| `/send <path>`, `/paste [caption]` | upload a file to the host (they approve) |
| `/get [name]` | save a file the host offered into `./jam-downloads/` |
| `/export` | take the transcript home (the host approves) |
| `/quit` | leave. The jam keeps running |

Three of **claude's own** commands run for you with no round trip at all: `/cost`, `/status` and
`/context` — exactly those three, and exactly bare. `/cost --json` is an argument the allowlist
has not read, so it asks like anything else. Their output lands on the shared screen.

Every **other** `/command` belongs to claude and becomes a request the host approves once (or
`always`, for this jam). `/exit`, `/clear` and `/resume` are refused outright — they would end
or wipe the session for everybody.

## Answering what claude is asking

claude-jam classifies the host's *current screen* two and a half times a second, and the `⚠` in
your status row says what is really there.

- **A question** — claude's own `AskUserQuestion` picker — is a product decision, so **anyone may
  `/answer <n>`**. No approval, first answer wins, and the room is told who answered what. (A
  host who started with `--answers host` keeps it to themselves.)
- **A permission** — a tool asking to be allowed — is a security grant. You can still `/answer <n>`,
  but it becomes a request: the host approves *that digit*, and the daemon types that one digit,
  only while the prompt is still really up and still says the same thing. You never get raw keys.
- **The free-text option** (`Type something.`) is raw keyboard access, so it stays the host's in
  every mode.
- **A dialog** with nothing numbered on it is nobody's to relay — the host takes the keyboard.

## What is never yours

- **F3** (attach the real TUI) is host **and loopback** only. If you need to answer a prompt,
  `/answer` is the way.
- The single-key approval bar (`a`/`d`/`i`) is the host's.
- Everything in [Hosting a Jam](Hosting-a-Jam#running-it)'s host-only list.

## Your message is never lost

Every message is written to the host's outbox (0600) before it is pasted, and deleted only once
the input box is seen to empty. If it cannot be confirmed you get

```
couldn't confirm your message reached claude — kept at <path> · /retry to send it again
```

Nothing is retyped or wiped behind your back, and `/outbox`, `/retry` and `↑`/`↓` are three
different ways to get it back.

## Leaving

`/quit` (or closing the client) leaves the jam running for everybody else. If the host ends it,
your client prints `<Host> ended the jam` and exits 0 — an orderly end is not a failure, and
there is nothing to reconnect to.

## Next

[Files and Export](Files-and-Export) · [Remote Access](Remote-Access) ·
[Security Model](Security-Model) · [Troubleshooting](Troubleshooting)
