# Files and Export

Three directions: a guest sends the host a file, the host offers one back, and a guest takes the
whole transcript home.

Everything a client writes lands in **its own** working directory, mode 0644, never executable,
and nothing here ever runs or opens what it just wrote.

## Guest → host: `/send` and `/paste`

```
/send ~/Downloads/spec.pdf
/paste                          # the clipboard as a PNG
/paste the failing screen       # …with a caption
```

The host is asked (`/accept-file` or `/deny-file`, or one key on the approval bar). On approval
the file lands in **`<host-cwd>/jam-uploads/`** and claude is told to look at it.

- **Cap: 20 MB.** Over that it is refused before any bytes move.
- The name is sanitized on both sides — a name with a path in it is refused, and a collision gets
  a numbered suffix rather than overwriting.
- One transfer in flight per person; a second while the first is still going is refused.
- `/paste` is **macOS only**: it reads a PNG off the mac clipboard (`pngpaste` when installed,
  otherwise the built-in `osascript`). Elsewhere, save the image and `/send` it.

## Host → guest: an offer, then `/get`

The host runs `/send <path>` too, but for them it **offers** the file rather than uploading it.
Every guest sees the offer; each one takes it with

```
/get              # the newest offer
/get spec.pdf     # a named one
```

which writes it into that guest's own **`./jam-downloads/`**.

- **Cap: 50 MB** for an offer.
- Nobody is made to take anything: an offer is a name and a size until somebody asks for it.

## `/export` — the transcript

```
/export
```

A guest asks; the host approves (`/allow-export` / `/deny-export`). The whole session transcript
arrives as **`./jam-session-<session-id>.jsonl`** in the guest's own directory, capped at 50 MB.

### Resuming it on your own machine

`/export` prints the recipe with your real values filled in. It is:

```sh
mkdir -p ~/.claude/projects/<slug>
cp jam-session-<id>.jsonl ~/.claude/projects/<slug>/<id>.jsonl
claude --resume <id>
```

`<slug>` is the **host's** working directory with every non-alphanumeric character turned into
`-`. A different cwd means a different folder, so use the slug the export printed rather than
inventing one — `ls ~/.claude/projects` to check what is there.

### What an export actually contains

**Everything claude saw in that session**: file contents it read, tool output, the whole
context. claude-jam strips its own join-token block and the raw token from the copy, and
**nothing else**. That is a courtesy, not a scrub.

**Run `/token new` after an export.** See [Security Model](Security-Model#export-scrubbing-is-best-effort).

## `/files` and `/diff`

Not transfers, but the other half of "what has this session touched":

```
/files            # every path a tool call read, wrote or edited — newest first, with counts
/diff             # git diff --stat of the host's working tree
/diff src/app.ts  # the real hunks for one path
```

- `/files` only knows what a **tool call announced** (an `Edit`/`Write`/`Read` `file_path`). A
  file changed by a shell command inside a `Bash` call is invisible to it — that is what `/diff`
  is for.
- `/diff` is `git diff`: the **unstaged** working tree only, capped at 120 lines. If the host's
  `--cwd` is not in a git repository it says so.
- Both go through the same best-effort secret mask as every other outbound row.

## The approval ladder these share

Uploads, offers, exports, guest commands and permission answers all use one ladder:
**default deny**, one request in flight per person, a **two-minute expiry**, and `always` for
standing approval that lives in daemon memory and dies with the daemon. Every refusal is sent to
that person's own client as a `!` line with the actual reason.

## Next

[Security Model](Security-Model) · [Joining a Jam](Joining-a-Jam) ·
[Troubleshooting](Troubleshooting)
