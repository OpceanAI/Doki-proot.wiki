# Platform Compatibility

## Supported Architectures

| Architecture | Status | Binaries | Notes |
|:-------------|:------:|:---------|:------|
| **ARM64 (AArch64)** | Full | All 7 binaries | Primary target, best tested |
| **ARMv7 (ARM 32-bit)** | Beta | 6 binaries (no doki-init-rust) | Functional, limited Rust support |
| **x86_64** | Build only | Must compile from source | No pre-built binaries |
| **x86 (32-bit)** | Not supported | — | — |
| **RISC-V64** | Partial | Architecture detection only | ptrace/arch.h ready, no binaries |
| **MIPS** | Partial | Architecture detection only | ptrace/arch.h ready, no binaries |

## ARM64 (AArch64) — Full Support

All features work on ARM64 Android/Termux:

| Component | Binary | Size | Status |
|:----------|:-------|:-----|:-------|
| CLI | `doki-android-arm64` | 6.6 MB | [OK] All 108 commands |
| Daemon | `dokid-android-arm64` | 8.7 MB | [OK] Docker API v1.44 |
| Compose | `doki-compose-android-arm64` | 7.4 MB | [OK] Full compose spec |
| Init (Go) | `doki-init-android-arm64` | 2.9 MB | [OK] PID 1 for microVMs |
| Init (Rust) | `doki-init-rust-android-arm64` | 413 KB | [OK] PID 1, 86% smaller |
| Proot wrapper | `doki-proot-android-arm64` | 14 KB | [OK] Daemon + direct mode |
| PRoot fork | `proot-android-arm64` | 1.2 MB | [OK] All security fixes |

### ARM64 Features

- [OK] Container lifecycle (run, stop, rm, exec, attach, logs)
- [OK] Image management (pull, push, build, tag, save, load)
- [OK] OCI Push to Docker Hub and any registry
- [OK] Registry authentication (token + basic auth)
- [OK] Compose with all features (long syntax, healthcheck, secrets)
- [OK] 8 distros (alpine, ubuntu, debian, arch, fedora, gentoo, opensuse, rocky)
- [OK] Networking (bridge, host, none, DNS, port forwarding)
- [OK] Volumes (local, tmpfs)
- [OK] Proot syscall interception with all security fixes
- [OK] Seccomp filter (80+ syscalls, modern syscalls allowed)
- [OK] MicroVM detection (KVM, Gunyah, GenieZone, Halla)
- [OK] doki-init-rust (Rust PID 1)
- [OK] Full ptrace support (34+ request types)
- [OK] PTRACE_GET_SYSCALL_INFO, PTRACE_SEIZE, PTRACE_PEEKSIGINFO

## ARMv7 (ARM 32-bit) — Beta

Most features work, some limitations:

| Component | Binary | Size | Status |
|:----------|:-------|:-----|:-------|
| CLI | `doki-linux-armv7` | 6.2 MB | [OK] All commands |
| Daemon | `dokid-linux-armv7` | 8.2 MB | [OK] Docker API v1.44 |
| Compose | `doki-compose-linux-armv7` | 7.0 MB | [OK] Full compose spec |
| Init (Go) | `doki-init-linux-armv7` | 2.7 MB | [OK] PID 1 for microVMs |
| Init (Rust) | — | — | [NO] No Rust cross-compiler |
| Proot wrapper | `doki-proot-android-armv7` | 13 KB | [OK] Daemon + direct mode |
| PRoot fork | — | — | [!] Use system proot |

### ARMv7 Limitations

| Feature | Status | Workaround |
|:--------|:-------|:-----------|
| doki-init-rust | [NO] Not available | Use `doki-init` (Go version, 2.7MB) |
| proot (fork) | [NO] Not cross-compiled | Use `pkg install proot` (Termux) |
| MicroVM | [NO] No KVM on most ARMv7 | Use proot or native mode |
| 32-on-64 ptrace | [!] Limited | FP register conversion disabled |

### ARMv7 Setup

```bash
# Install ARMv7 binaries
curl -L https://github.com/OpceanAI/Doki/releases/download/v0.9.1/doki-linux-armv7 -o $PREFIX/bin/doki
curl -L https://github.com/OpceanAI/Doki/releases/download/v0.9.1/dokid-linux-armv7 -o $PREFIX/bin/dokid
curl -L https://github.com/OpceanAI/Doki/releases/download/v0.9.1/doki-compose-linux-armv7 -o $PREFIX/bin/doki-compose
curl -L https://github.com/OpceanAI/Doki/releases/download/v0.9.1/doki-init-linux-armv7 -o $PREFIX/bin/doki-init
curl -L https://github.com/OpceanAI/Doki/releases/download/v0.9.1/doki-proot-android-armv7 -o $PREFIX/bin/doki-proot
chmod +x $PREFIX/bin/doki*

# Install proot from Termux (needed for doki-proot wrapper)
pkg install proot
```

## Feature Matrix

| Feature | ARM64 | ARMv7 | x86_64 |
|:--------|:-----:|:-----:|:------:|
| `doki run` | [OK] | [OK] | [OK]* |
| `doki pull` | [OK] | [OK] | [OK]* |
| `doki push` | [OK] | [OK] | [OK]* |
| `doki build` | [OK] | [OK] | [OK]* |
| `doki exec` | [OK] | [OK] | [OK]* |
| `doki attach` | [OK] | [OK] | [OK]* |
| `doki compose` | [OK] | [OK] | [OK]* |
| `doki login` | [OK] | [OK] | [OK]* |
| `--distro` | [OK] | [OK] | [OK]* |
| Proot mode | [OK] | [OK] | [OK]* |
| Namespace mode | [OK] | [OK] | [OK]* |
| MicroVM mode | [OK] (requires hardware) | [NO] | [OK] (requires hardware) |
| doki-init-rust | [OK] | [NO] | [OK]* |
| doki-proot (fork) | [OK] | [!] | [OK]* |

\* Must compile from source
 (requires hardware) Requires compatible hardware (KVM, Gunyah, GenieZone, Halla)

## Performance by Platform

| Platform | Binary Size (doki) | Pull alpine | Start container |
|:---------|:-------------------:|:-----------:|:---------------:|
| ARM64 Android | 6.6 MB | 2.1s | 10ms |
| ARMv7 Android | 6.2 MB | 2.5s | 12ms |
| x86_64 Linux | ~6 MB | 1.8s | 8ms |

## Recommendations

| Use Case | Recommended Platform |
|:---------|:---------------------|
| Android phone (modern) | ARM64 — full support, best performance |
| Android tablet (older) | ARMv7 — works, use system proot |
| Raspberry Pi 4/5 | ARM64 — full support |
| Raspberry Pi 2/3 | ARMv7 — works with system proot |
| Linux server | x86_64 — compile from source |
| CI/CD pipeline | x86_64 — compile from source |
| Development | ARM64 or x86_64 — full debugging support |
