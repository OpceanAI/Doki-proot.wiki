# Architecture

## Components

### 1. Wrapper (`doki-proot-main.c`)

The 14KB wrapper binary that:
- Forks into daemon mode
- Creates PID file
- Sets up signal handlers
- Listens on Unix socket for JSON commands

### 2. Daemon (`daemon.c`)

Main event loop that:
- Accepts JSON commands via Unix socket
- Parses commands: exec, health, config, shutdown, subscribe, unsubscribe
- Enforces 30-second request timeout
- Forwards SIGINT/SIGTERM to tracees

### 3. JSON IPC Protocol

Commands are JSON objects sent over Unix socket:

```json
// exec command
{"action":"exec","path":"/bin/sh","argv":["-c","echo hello"],"env":["HOME=/root"]}

// health check
{"action":"health"}

// shutdown
{"action":"shutdown"}

// subscribe
{"action":"subscribe","events":["exit","signal"]}
```

### 4. PRoot Core (`proot/src/`)

The full PRoot source tree with customizations:

| Directory | Purpose |
|:---------|:--------|
| `syscall/` | Syscall translation, seccomp filtering, sysnums |
| `ptrace/` | Ptrace request handling, register management |
| `tracee/` | Tracee state, memory operations, events |
| `path/` | Path canonicalization, binding translation |
| `loader/` | ELF loader with assembly stubs |
| `extension/` | fake_id0, hidden_files, port_switch, sysvipc |

## Memory Layout

Each tracee (tracked process) maintains:
- 4 register copies: CURRENT, ORIGINAL, MODIFIED, ORIGINAL_SECCOMP_REWRITE
- ~864 bytes per register copy
- Memory regions mapped via mmap

## Signal Handling

- Child processes reset all signal handlers to default
- SIGINT/SIGTERM forwarded to tracees for proper cleanup
- SIGHUP triggers container restart if configured

## Security

- Buffer overflow protection: rejects JSON payloads > 1MB
- Seccomp filter: DENY 30+ dangerous syscalls, ALLOW after DENY
- Path traversal: canonicalization with bounds checking
- Hidden files: .wh. prefix and .wh..wh..opq handling