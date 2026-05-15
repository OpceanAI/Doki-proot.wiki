# Doki-Proot Wiki

Doki-Proot is a fork of PRoot with JSON IPC daemon mode, designed specifically for the Doki container engine. It provides userspace chroot emulation with seccomp filtering and syscall interception.

**Doki website:** [https://doki.opceanai.com](https://doki.opceanai.com)

## Quick Links

| Page | Description |
|:-----|:------------|
| [Home](Home) | This page |
| [Installation](Installation) | Building and installing doki-proot |
| [Architecture](Architecture) | Two-binary system, how Doki connects, security fixes |
| [Platform Compatibility](Platform-Compatibility) | ARM64 vs ARMv7 features, binaries, performance |
| [Release Notes](Release-Notes) | Changelog and version history |

## Overview

Doki-Proot is a minimal wrapper (14KB) around the full PRoot source tree (28,350 lines of C). It replaces the traditional interactive `proot` CLI with a daemon that accepts JSON commands over a Unix socket.

### Key Features

- **Daemon Mode:** Runs as a background service, accepts JSON IPC commands
- **JSON Protocol:** exec, health, config, shutdown, subscribe/unsubscribe commands
- **PID File:** Records daemon PID for health checks
- **Umask:** Inherits and resets umask in child processes
- **Signal Handling:** Resets signal handlers in child, forwards SIGINT/SIGTERM to tracees
- **30s Timeout:** Request timeout to prevent hangs
- **Buffer Overflow Protection:** Rejects oversized JSON payloads

### Architecture

```
doki-proot (wrapper, 14KB)
    |
    +-- daemon (main loop, JSON IPC)
    |       +-- PID file management
    |       +-- Request parsing (exec, health, config, shutdown)
    |       +-- Signal handling
    |       +-- Timeout enforcement
    |
    +-- proot (full PRoot source, 28K lines C)
            +-- syscall interception (ptrace)
            +-- path translation (link2symlink, binding)
            +-- seccomp filtering
            +-- loader (ELF execution)
            +-- extension/ (fake_id0, hidden_files, port_switch, sysvipc)
```

## Version

Current version: **v0.9.1** (2026-05-14)

See [Release Notes](Release-Notes) for the complete changelog.