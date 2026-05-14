# Release Notes

## v0.9.1 (2026-05-14)

### New Features

- **7 new ptrace requests**: PTRACE_GET_SYSCALL_INFO, PTRACE_SEIZE, PTRACE_INTERRUPT, PTRACE_LISTEN, PTRACE_PEEKSIGINFO, PTRACE_GETSIGMASK, PTRACE_SETSIGMASK, PTRACE_GET_RSEQ_CONFIGURATION, PTRACE_SECCOMP_GET_FILTER
- **Loader hardening**: NULL cursor validation, auxv bounds check (max 64 entries), FATAL exit code changed from 182 to 219
- **Memory fixes**: read_string partial data handling, alloc_mem overflow check
- **compat.h**: Added compatibility defines for new ptrace requests

### Bug Fixes

| Fix | File | Description |
|:-----|:-----|:-----------|
| TOCTOU guard | canon.c | Symlink race condition on lstat→readlink |
| SIGINT/SIGTERM forwarding | event.c | Signals now delivered to tracees |
| sysvipc shm limit | sysvipc_shm.c | 400KB → 64MB |
| hidden_files VLA | extension/ | 64KB stack limit to prevent overflow |
| hidden_files EOF loop | extension/ | Infinite loop on getdents end |
| port_switch | extension/ | stderr output, UDP support, dead code removal |

### Architecture Detection

- RISC-V64 added
- MIPS added

### Security

- SECCOMP_RET_KILL → SECCOMP_RET_ALLOW (forward compatibility)
- 20+ modern syscalls added to sysnums.list

---

## v0.9.0 (2024)

### Initial Release

- Forked from PRoot with JSON IPC daemon mode
- 14KB wrapper binary
- exec, health, config, shutdown, subscribe/unsubscribe commands
- PID file management
- Umask handling
- Signal reset in child processes
- 30-second request timeout