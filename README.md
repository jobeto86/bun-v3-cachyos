# Bun (x86-64-v3) for CachyOS

Optimized build of **Bun** for **CachyOS** using the **x86-64-v3** microarchitecture level (AVX2, BMI2, FMA).

## Quick Installation (Binary)

From AUR:

```bash
yay -S bun-v3-bin
```

Or directly from Releases:

```bash
sudo pacman -U https://github.com/jobeto86/bun-v3-cachyos/releases/download/v1.3.10-v3/bun-v3-1.3.10-1-x86_64.pkg.tar.zst
```

## Building from source

```bash
git clone https://github.com/jobeto86/bun-v3-cachyos.git
cd bun-v3-cachyos
makepkg -si
```

## What's different from vanilla Arch bun?

- **`-march=x86-64-v3 -O3`** for C/C++ stages (WebKit/JSC)
- **`-Dzig_target_mcpu=x86_64_v3`** for Zig stages
- V8-like JIT in JavaScriptCore benefits from AVX2/FMA
- Drop-in replacement: `provides=('bun')`, same paths and behavior

## Technical Details

| | |
|---|---|
| **Bun** | 1.3.10 |
| **Arch level** | x86-64-v3 |
| **Target OS** | CachyOS / Arch Linux |
| **Requires** | CPU with AVX2 support (Intel Haswell+ / AMD Zen+) |

---
*Maintained by [jobeto86](https://github.com/jobeto86)*
