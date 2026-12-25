# Build recipe

Target: Netgear R6080 (`ramips/mt76x8`, device `netgear_r6080`),
OpenWrt 25.12.6.

## 1. Get the source

```sh
git clone https://github.com/openwrt/openwrt.git
cd openwrt
git checkout v25.12.6   # or the exact 25.12.6 release tag/commit you trust
./scripts/feeds update -a
./scripts/feeds install -a
```

## 2. Seed config

```sh
cp /path/to/this/repo/config/seed.config .config
make defconfig
```

Notes:

- The seed pins dated library package names (e.g. `libubox20260213`).
  Those rename between releases; on any other branch, regenerate the seed
  (`./scripts/diffconfig.sh`) instead of copying it blindly, and re-verify
  the custom symbols: `CONFIG_KERNEL_SWAP=y`, zram lz4 backend/default,
  debugfs off, `CONFIG_USE_GC_SECTIONS=y`, busybox applet removals,
  ppp restored, apk removed.
- `make defconfig` expanding the seed is expected; the seed is the delta,
  not the full `.config`.

## 3. BusyBox no-mips16

In `package/utils/busybox/Makefile`, force:

```make
PKG_BUILD_FLAGS:=lto no-mips16
```

(Upstream makes `no-mips16` conditional on non-soft-float; this target is
soft-float, so the condition must be dropped.) Expect busybox to grow
slightly; the reference build still came out one 64 KiB padding step
smaller overall after the diet changes.

## 4. Optional files overlay

If you add a `files/` overlay (e.g. `scripts/oom-protect` into
`files/etc/init.d/oom-protect`, sysctl drop-ins), normalize permissions
**before** building:

```sh
find files -type d -exec chmod 755 {} +
find files -type f -exec chmod 644 {} +
chmod 755 files/etc/init.d/*   # scripts that must execute
```

770 directories in the overlay bake into squashfs and hang the boot
(non-root daemons cannot traverse `/etc`/`/usr`). See README warnings.

Suggested sysctls (via `files/etc/sysctl.d/99-diet.conf` or uci-defaults):

```
vm.swappiness=35
vm.min_free_kbytes=4096
net.netfilter.nf_conntrack_max=8192
```

## 5. Build

```sh
make -j$(nproc)
```

Output: `bin/targets/ramips/mt76x8/openwrt-25.12.6-ramips-mt76x8-netgear_r6080-squashfs-sysupgrade.bin`

Reference size: 6,226,187 (generic release) bytes (limit 7,733,248). Yours will differ with
overlay contents.

## 6. Verify before flashing

Run every gate in [verification.md](verification.md). Do not skip the
unsquashfs permission listing.
