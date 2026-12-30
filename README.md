# OpenCode OS in Blood

A Blood rewrite of OpenCode OS: the same desktop UI, served by a native
Blood program instead of Electron. Built with [Blood](https://blood-lang.org)
0.0.26 (`anomalyco/blood`), the language OpenCode's own toolchain is set up for
on this machine.

## Status: Phase 2 done

| Piece | State |
| --- | --- |
| HTTP server (`http` package) | done |
| Static file serving of `../opencode-os/public` (index, CSS, JS, Monaco, fonts, content types, traversal-safe) | done |
| `GET /api/health` | done |
| `GET /api/bootstrap` | done |
| `GET /api/system` (host, uptime, load, memory from `/proc`) | done |
| Files API: `GET /api/fs/list`, `GET /api/fs/read` (traversal-safe, 2 MiB text cap) | done |
| Terminal (WebSocket + `pty` package) | next |
| Trash, audit log | later |

## Run

```sh
export PATH="$HOME/.blood/bin:$PATH"
cd opencode-os-blood
blood test      # unit tests
blood run       # serves http://127.0.0.1:4174
```

`blood check` and `blood lint` are clean. The web root defaults to
`../opencode-os/public` (relative to the working directory); the page loads and
renders, while the apps that need the Node backend (Files, Terminal, System)
report their errors until the next phases port their APIs.

## Layout

```text
opencode-os-blood/
├── package.blood   # manifest: deps (http), capabilities and grants
├── main.blood      # server: static files + JSON APIs
└── package.lock
```
