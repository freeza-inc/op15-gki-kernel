# OnePlus 15 (ColorOS 17) Kernel

Custom `android16-6.12.69` kernel for the OnePlus 15 (`SM8850`) running ColorOS 17, built with KernelSU-Next variants, SUSFS `v2.4.0`, BORE, ADIOS, DAMON, NTSync, and BBRv3.

## Included

- [SUSFS](https://gitlab.com/simonpunk/susfs4ksu) (`v2.4.0`)
- BORE CPU scheduler (2 ms sub-tick base slice), ADIOS I/O scheduler, MGLRU (1000 ms working-set `min_ttl_ms`), and DAMON memory reclaim
- Curated power, memory, and compositing patches (`opt`: `dma-buf` sysfs stats kobject bypass, `watermark_boost_factor=0`, `alarmtimer` min wakeup timeout, `s2idle` redundant wake suppression, PCI `PME_TIMEOUT=4000`)
- NTSync (`CONFIG_NTSYNC=y`) and Droidspaces (`CONFIG_SYSVIPC=y` kABI-safe union, `CONFIG_PID_NS=y`, `CONFIG_USER_NS=y`, `CONFIG_POSIX_MQUEUE=y`, `oplus_bsp_midas` ghost-task guard)
- Clang `-O2 -mcpu=oryon-1 -mno-outline` with AutoFDO (supports custom `kernel.afdo` URL/SHA-256 override) and MLGO (`lto: none`)
- BBRv3, TTL/HL target, `IP_SET`, IPv6 NAT, and Unicode filename fixes
- `CONFIG_LIST_HARDENED=y` and 6.12 security backports
- Baseband Guard kept off (`bbg: false`) for EFISP compatibility

Built and booted on ColorOS 17 (`OP15-COS17`). See [docs](docs/README.md) for configuration notes and the patch list.

## Repository

- [`configs/a16/OP15-COS17.json`](configs/a16/OP15-COS17.json): device profile and feature toggles
- [`manifests/a16/oneplus_15_6.12.69_gki_w.xml`](manifests/a16/oneplus_15_6.12.69_gki_w.xml): pinned GKI 6.12.69 manifest
- [`.github/workflows/`](.github/workflows/build-kernel-release.yml): build, release, cache, and CI check workflows
- [`docs/`](docs/README.md): improvement notes, changelog, and roadmap
