# f

f is for focus. A task stack for your terminal — when you get pulled into something new, push it onto the stack so you don't lose track of what you were doing before.

- **Never lose track** of what you were doing before a distraction
- **Instant commands** via in-memory daemon
- **Timestamped log** of all work sessions for later review

## Install

### Homebrew

```
brew tap mattmanning/tap
brew install f
```

### Go

```
go install github.com/mattmanning/f@latest
```

### From source

```
git clone https://github.com/mattmanning/f.git
cd f
go build -o f
```

## Usage

```
f push "fix auth bug"
# Started: fix auth bug

f push "review PR #42"
# Paused: fix auth bug
# Started: review PR #42

f
# review PR #42 (working for 12m)

f switch
# Paused: review PR #42
# Resuming: fix auth bug

f queue "update docs"
# Queued: update docs

f pop
# Done: fix auth bug (25m)
# Resuming: review PR #42

f drop
# Dropped: review PR #42 (3m)
# Resuming: update docs

f log
# [2026-02-20 14:30] pushed     "fix auth bug" (worked 12m)
# [2026-02-20 14:42] switched   "review PR #42" (worked 3m)
# [2026-02-20 14:55] popped     "fix auth bug" (worked 13m)

f history
# fix auth bug
#   Started:  2026-02-20 14:30
#   Finished: 2026-02-20 14:55
#   Duration: 25m
```

`f stack` launches an interactive TUI for choosing which task to work on. Use arrow keys to pick a task and press enter to move it to the top of the stack.

```
f stack
# → review PR #42 (working for 3m)
#   update docs
```

## How it works

A tiny daemon runs in the background, holding your task stack in memory for fast commands. It starts automatically on first use and communicates over a Unix socket at `~/.f/f.sock`.

State is persisted to `~/.f/state.json` on every change, so nothing is lost if the daemon is killed. A log of completed tasks is appended to `~/.f/log.jsonl`.

## Commands

| Command | Description |
|---|---|
| `f` | Show the current task |
| `f stack` | Interactive task reorder (or show full stack if non-interactive) |
| `f push <description>` | Push a new task onto the stack |
| `f pop` | Complete the current task and resume the previous one |
| `f drop` | Abandon the current task and resume the previous one |
| `f switch` | Swap the top two tasks |
| `f queue <description>` | Add a task to the bottom of the stack |
| `f log` | Show all task activity (pushes, pops, switches) |
| `f history` | Show completed tasks with start/finish times and durations |
| `f --help` | Show help |

## Data

All data is stored in `~/.f/`:

```
~/.f/
├── f.sock       # Unix socket for daemon communication
├── f.pid        # Daemon process ID
├── state.json   # Current task stack
└── log.jsonl    # Timestamped work sessions
```
