# Installation

## Requirements

- Linux kernel with ptrace support
- `make` and C compiler (gcc/clang)
- Optional: proot for fallback

## Build from Source

```bash
# Clone the repository
git clone https://github.com/OpceanAI/Doki-proot.git
cd Doki-proot/proot/src

# Build proot (the core binary)
make -j$(nproc)

# Build the wrapper
cd ../..
make
```

## Output Binaries

| Binary | Size | Description |
|--------|------|-------------|
| `build/proot` | ~1.1 MB | Core PRoot binary |
| `build/doki-proot-android-arm64` | 14 KB | Wrapper with JSON IPC daemon |

## Installation

```bash
# Copy to system PATH
cp build/doki-proot-android-arm64 $PREFIX/bin/doki-proot
chmod +x $PREFIX/bin/doki-proot
```

## Dependencies

- No external dependencies (statically linked)
- Requires kernel support for ptrace

## Cross-Compilation

The build system supports cross-compilation:

```bash
# ARM64 (Android/Termux)
make ARCH=arm64

# ARMv7
make ARCH=armv7

# x86_64
make ARCH=x86_64
```

## Testing

```bash
# Run the test suite
cd proot/src
make test
```

This runs the built-in test cases for syscall translation, path binding, and memory operations.