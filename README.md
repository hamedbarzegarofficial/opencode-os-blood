# OpenCode OS in Blood

A Blood rewrite of OpenCode OS: the same desktop UI, served by a native
Blood program instead of Electron. Built with [Blood](https://blood-lang.org)
0.0.26 (`anomalyco/blood`), the language OpenCode's own toolchain is set up for
on this machine.

## Status: Phase 3 done

| Piece | State |
| --- | --- |
| HTTP server (`http` package) | done |
| Static file serving of `../opencode-os/public` (index, CSS, JS, Monaco, fonts, content types, traversal-safe) | done |
| `GET /api/health` | done |
| `GET /api/bootstrap` | done |
| `GET /api/system` (host, uptime, load, memory, CPU from `/proc`) | done |
| Files API: `list`, `read`, `download`, `stat` (traversal-safe, 2 MiB text cap) | done |
| Terminal over HTTP polling + real `pty` (`open`/`input`/`output`/`resize`/`close`/`caps`) | done |
| Mutations: `write`, `mkdir`, `rename`, `op` (copy/move), trash (list/restore/delete) | done |
| Recent list, audit log, embedded OpenCode app (`opencode pair`) | done |
| `GET /api/caps` (terminal: poll, chunked_upload: true) | done |
| Chunked upload (`/api/fs/upload/chunk`, any size; each request stays under the 1 MiB body cap) | done |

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
