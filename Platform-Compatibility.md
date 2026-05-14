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
| CLI | `doki-android-arm64` | 6.6 MB | ✅ All 108 commands |
| Daemon | `dokid-android-arm64` | 8.7 MB | ✅ Docker API v1.44 |
| Compose | `doki-compose-android-arm64` | 7.4 MB | ✅ Full compose spec |
| Init (Go) | `doki-init-android-arm64` | 2.9 MB | ✅ PID 1 for microVMs |
| Init (Rust) | `doki-init-rust-android-arm64` | 413 KB | ✅ PID 1, 86% smaller |
| Proot wrapper | `doki-proot-android-arm64` | 14 KB | ✅ Daemon + direct mode |
| PRoot fork | `proot-android-arm64` | 1.2 MB | ✅ All security fixes |

### ARM64 Features

- ✅ Container lifecycle (run, stop, rm, exec, attach, logs)
- ✅ Image management (pull, push, build, tag, save, load)
- ✅ OCI Push to Docker Hub and any registry
- ✅ Registry authentication (token + basic auth)
- ✅ Compose with all features (long syntax, healthcheck, secrets)
- ✅ 8 distros (alpine, ubuntu, debian, arch, fedora, gentoo, opensuse, rocky)
- ✅ Networking (bridge, host, none, DNS, port forwarding)
- ✅ Volumes (local, tmpfs)
- ✅ Proot syscall interception with all security fixes
- ✅ Seccomp filter (80+ syscalls, modern syscalls allowed)
- ✅ MicroVM detection (KVM, Gunyah, GenieZone, Halla)
- ✅ doki-init-rust (Rust PID 1)
- ✅ Full ptrace support (34+ request types)
- ✅ PTRACE_GET_SYSCALL_INFO, PTRACE_SEIZE, PTRACE_PEEKSIGINFO

## ARMv7 (ARM 32-bit) — Beta

Most features work, some limitations:

| Component | Binary | Size | Status |
|:----------|:-------|:-----|:-------|
| CLI | `doki-linux-armv7` | 6.2 MB | ✅ All commands |
| Daemon | `dokid-linux-armv7` | 8.2 MB | ✅ Docker API v1.44 |
| Compose | `doki-compose-linux-armv7` | 7.0 MB | ✅ Full compose spec |
| Init (Go) | `doki-init-linux-armv7` | 2.7 MB | ✅ PID 1 for microVMs |
| Init (Rust) | — | — | ❌ No Rust cross-compiler |
| Proot wrapper | `doki-proot-android-armv7` | 13 KB | ✅ Daemon + direct mode |
| PRoot fork | — | — | ⚠️ Use system proot |

### ARMv7 Limitations

| Feature | Status | Workaround |
|:--------|:-------|:-----------|
| doki-init-rust | ❌ Not available | Use `doki-init` (Go version, 2.7MB) |
| proot (fork) | ❌ Not cross-compiled | Use `pkg install proot` (Termux) |
| MicroVM | ❌ No KVM on most ARMv7 | Use proot or native mode |
| 32-on-64 ptrace | ⚠️ Limited | FP register conversion disabled |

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
| `doki run` | ✅ | ✅ | ✅* |
| `doki pull` | ✅ | ✅ | ✅* |
| `doki push` | ✅ | ✅ | ✅* |
| `doki build` | ✅ | ✅ | ✅* |
| `doki exec` | ✅ | ✅ | ✅* |
| `doki attach` | ✅ | ✅ | ✅* |
| `doki compose` | ✅ | ✅ | ✅* |
| `doki login` | ✅ | ✅ | ✅* |
| `--distro` | ✅ | ✅ | ✅* |
| Proot mode | ✅ | ✅ | ✅* |
| Namespace mode | ✅ | ✅ | ✅* |
| MicroVM mode | ✅† | ❌ | ✅† |
| doki-init-rust | ✅ | ❌ | ✅* |
| doki-proot (fork) | ✅ | ⚠️ | ✅* |

\* Must compile from source
† Requires compatible hardware (KVM, Gunyah, GenieZone, Halla)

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
