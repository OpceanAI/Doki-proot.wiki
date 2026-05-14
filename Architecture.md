# Architecture

## Two Binary System

Doki-Proot is split into two separate binaries:

| Binary | Size | Purpose |
|--------|------|---------|
| `doki-proot` | 14 KB | Thin wrapper — daemon mode or direct exec |
| `proot` | 1.2 MB | Full PRoot fork — syscall interception, ptrace, path translation |

They are NOT the same binary. `doki-proot` calls `proot` via `execvp()`.

## How Doki Connects

```
doki run alpine sh
  → dokid (API server)
    → runtime.Create()
      → proot.Manager.Exec()
        → exec.Command("doki-proot", "-r", rootfs, "-b", "/proc", ...)
          → doki-proot receives args
            → execvp("proot", ["-r", rootfs, "-b", "/proc", ...])
              → proot does the actual syscall interception
```

**Doki never communicates with proot via socket.** It runs `doki-proot` as a child process with proot-style arguments. The wrapper then calls `execvp("proot", ...)` to execute the real proot binary.

## doki-proot Modes

### Direct Mode (default, used by Doki)

When run with arguments (like `-r rootfs -b /proc`), doki-proot acts as a transparent pass-through:

```c
// doki-proot-main.c line 526-542
execvp("proot", proot_argv);           // try PATH
execv("/data/data/com.termux/files/usr/bin/proot", proot_argv);  // fallback
```

### Daemon Mode (`--daemon`)

When run with `--daemon`, doki-proot listens on a Unix socket for JSON IPC:

```bash
doki-proot --daemon --socket /tmp/doki-proot.sock
```

The daemon handles:
- `exec` — fork + exec proot, stream stdout/stderr back via JSON
- `health` — return PID and status
- `config` — store hidden_files, port_map settings
- `shutdown` — graceful shutdown

```json
{"type":"exec","id":"c1","cmd":["/bin/sh","-c","echo hello"],"env":["HOME=/root"]}
{"type":"health"}
{"type":"shutdown"}
```

## proot Binary (the fork)

The `proot` binary (1.2 MB) is the full PRoot source tree with Doki-specific modifications:

| Component | File | Purpose |
|:----------|:-----|:--------|
| Syscall translation | `syscall/enter.c`, `exit.c` | Translates syscalls between host and guest |
| Seccomp filter | `syscall/seccomp.c` | Blocks dangerous syscalls (DENY 30+, ALLOW after DENY) |
| Ptrace handling | `ptrace/ptrace.c` | 34+ ptrace request types, 32-on-64 conversion |
| Memory ops | `tracee/mem.c` | process_vm_readv/writev with ptrace fallback |
| Path canonicalization | `path/canon.c` | Symlink resolution with TOCTOU guard |
| Bind mounts | `path/binding.c` | Path translation between host and guest |
| ELF loader | `loader/loader.c` | Position-independent loader with assembly stubs |
| fake_id0 | `extension/fake_id0/` | Root emulation (chown, chmod, etc.) |
| link2symlink | `extension/link2symlink/` | Hardlink-to-symlink conversion |
| hidden_files | `extension/hidden_files/` | .wh. whiteout handling |
| port_switch | `extension/port_switch/` | TCP/UDP port forwarding |
| sysvipc | `extension/sysvipc/` | Shared memory, semaphores, message queues |

## Where Each Binary Lives

```
$PREFIX/bin/
├── doki              (6.6 MB) — CLI
├── dokid             (8.7 MB) — Daemon
├── doki-compose      (7.4 MB) — Compose
├── doki-init         (2.9 MB) — PID 1 (Go)
├── doki-init-rust    (413 KB) — PID 1 (Rust)
├── doki-proot        (14 KB)  — Wrapper
└── proot             (1.2 MB) — PRoot fork
```

`doki-proot` looks for `proot` in:
1. Same directory as itself
2. PATH (`/data/data/com.termux/files/usr/bin/proot`)
3. System proot (`/usr/bin/proot`)

## Security Fixes in proot (not in upstream)

| Fix | File | Description |
|:-----|:-----|:-----------|
| SECCOMP_RET_ALLOW | `syscall/seccomp.c` | Forward compat with new Linux syscalls |
| TOCTOU guard | `path/canon.c` | Symlink race condition prevention |
| VLA limit 64KB | `extension/hidden_files` | Stack overflow prevention |
| fake_id0 brace fix | `extension/fake_id0/helper_functions.c` | GID emulation corrected |
| link2symlink UB | `extension/link2symlink` | Undefined behavior on long paths |
| sysvipc 64MB | `extension/sysvipc/sysvipc_shm.c` | Shared memory limit (was 400KB) |
| 20+ modern syscalls | `syscall/sysnums.list` | io_uring, pidfd, landlock, etc. |
| 7 new ptrace requests | `ptrace/ptrace.c` | GET_SYSCALL_INFO, SEIZE, etc. |

## Signal Handling

- Child processes reset all signal handlers to default
- SIGINT/SIGTERM forwarded to tracees for proper cleanup
- SIGHUP triggers container restart if configured

## Memory Layout

Each tracee (tracked process) maintains:
- 4 register copies: CURRENT, ORIGINAL, MODIFIED, ORIGINAL_SECCOMP_REWRITE
- ~864 bytes per register copy
- Memory regions mapped via mmap
