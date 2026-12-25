# Netgear R6080 — T3 diet OpenWrt build

A documented custom OpenWrt build for a router most people would throw away: the Netgear R6080 (AC1000), MediaTek MT7628AN, 64 MiB RAM, 8 MiB flash, 10/100 Ethernet. Base OpenWrt 25.12.6, kernel 6.12.112, built from source with the full buildroot.

This build exists because stock OpenWrt on 64 MiB is a memory-management exercise. The package manager alone can exhaust RAM pulling indexes. Every choice here is measured against two budgets that never stop mattering: bytes of flash and megabytes of free memory under an evening of streaming.

Status: the diet+busybox variant described here runs in production on the author's R6080, two clean boots at flash time and multi-day uptime since, including a 9-day stretch with no reboot. The sanitized generic binary is published in this repo with its boot-test status stated plainly in the README: the house variant is production-proven, the exact generic binary has not yet had its own two-boot hardware test.

## What changed and why

### Kernel swap actually enabled, zram with lz4

The headline fix. Stock 25.12 kernels for this target ship zram with an LZO-only backend, and in the first custom build zram was present but inert because kernel swap support was off. The T3 buildroot build sets `CONFIG_KERNEL_SWAP=y` and switches the zram backend to lz4 (`CONFIG_KERNEL_ZRAM_BACKEND_LZ4`, default compressor lz4). Result: about 28 MB of compressed swap, swappiness 35, actively used under pressure instead of decorative.

### Diet kernel and busybox

- `DEBUG_FS` and mac80211 debugfs off.
- Garbage-collected kernel sections on.
- HTB/HFSC/TBF qdiscs removed; cake and ingress kept, because cake is the queue discipline this build actually runs.
- `conntrack_max` 8192 with `min_free` 4096 sysctls, sized for the hardware instead of inherited defaults.
- Busybox built without MIPS16, so the shell scripts that sample router state every minute execute faster on this CPU. Measured sampler runtime dropped to roughly 0.1–0.3 seconds per run.

Measured effect at flash time: MemAvailable about 20 MB after boot, against about 13.1 MB for the pre-diet T3 baseline. On a 64 MiB router that difference is the whole game.

### Packages: add what earns its flash, remove what endangers RAM

Added, each measured:

- SQM with cake (`sqm-scripts`, `tc-tiny`, cake/IFB kernel modules) for bufferbloat control.
- WireGuard (`kmod-wireguard`, `wireguard-tools`, LuCI protocol support), about 64 KB padded. Present and ready; keys and interfaces are the owner's to configure.
- `zram-swap`.
- LuCI trimmed to the core portal: base, admin, network, status, system, firewall, SQM, bootstrap theme, IPv6 and WireGuard protocol support.

Removed, deliberately:

- `apk` package manager and attended sysupgrade. On this hardware, pulling package indexes can exhaust memory and take the router down; it happened. Updates are rebuild-and-flash, which is also how the image stays reproducible.
- PPPoE stack. The WAN here is DHCP; shipping PPPoE is flash spent on a protocol that will never run. A generic build for other owners should restore it, and the public variant plan does.
- LuCI collections and extras that drag the package manager back in.

Image size for the running diet+busybox variant: 6,095,115 bytes against a device limit of 7,733,248 bytes, leaving about 1.6 MB of headroom and about 1.3 MB of free overlay after flash.

### DNS: blocklist in the router, forced through it

A small ad/tracker blocklist (3,634 domains: Peter Lowe list plus additions) lives in dnsmasq config, with both A and AAAA sinkhole lines per domain; one line alone leaks IPv6 answers upstream, which testing caught. Larger lists do not fit the overlay and belong on a Pi-class device.

DNS is forced in this build: LAN port-53 traffic (IPv4 and IPv6) is redirected to the router resolver and outbound DNS-over-TLS on port 853 is rejected, so clients with hardcoded resolvers still pass through the blocklist. DNS-over-HTTPS on port 443 to hardcoded IPs remains an open hole, stated plainly. Upstream resolvers are a local choice; benchmarking from this house found one popular privacy resolver stalling for seconds on this ISP path while another answered in tens of milliseconds, so measure from your own line instead of copying anyone's pick, including this one.

### OOM protection and sampler discipline

dnsmasq and hostapd carry `oom_score_adj` of -800, re-applied on a loop, so memory pressure kills something expendable before it kills name resolution or Wi-Fi. That ordering was earned: an earlier incident had five per-minute sampler scripts fire in the same second during evening streaming, memory bottomed out, the kernel OOM-killed dnsmasq, and the router rebooted. Fixes that followed and stuck: sampler start times staggered across the minute, heavier samplers slowed or retired, and the OOM protection above.

### Wi-Fi notes for this hardware

Channels are pinned, not auto: 2.4 GHz channel 6 HT20, 5 GHz channel 157 VHT40, chosen from a neighbor scan. Regulatory domain must be set explicitly; with it unset, the radios run the world domain, UNII-3 channels are forbidden, and hostapd fails with a misleading "hardware does not support configured channel." The mt76x2e radio also fails its first start attempt often and catches on retry; a cold reboot recovers it more reliably than restarting Wi-Fi. Tailscale cannot run on this router: the package alone is several times the free flash, before RAM. Bridge through another LAN device if you need it.

## What this build does not contain

No personal configuration, passwords, keys, logs, tunnel endpoints, or house-specific scripts belong in a public image, and none are described here beyond the generic mechanisms above. Monitoring samplers that report to the author's systems are house tooling, not router features. The generic public variant, when it clears its boot test, ships stock ISP DNS, PPPoE restored, SQM installed but disabled with tune-then-enable instructions, and no blocklist baked in.

## Flashing and rollback, honestly

The R6080 has a single flash bank. A bad image means recovery over Ethernet with nmrpflash or UART, so the rollback kit is not optional: stock sysupgrade image, config backup taken off-device, Ethernet cable, and a wired laptop. Validate the image hash, run `sysupgrade -T` before flashing, keep settings unless you intend to reprovision from zero, and never flash while anyone depends on the connection.

One buildroot quirk worth knowing: the from-source image carried an empty board ID, so `sysupgrade -T` reported "device not supported" while the model matched, and flashing required `--force`. That is a defect to fix in the generic build, not a step to normalize for other owners.

## Files in this repo

- [build.md](build.md) — how the image is built, T2 ImageBuilder versus T3 buildroot, and the exact package deltas.
- [measurements.md](measurements.md) — sizes, memory numbers, boot verification, and the incidents that shaped the design.
- [safety.md](safety.md) — gates before a public binary, rollback procedure, and known limits.
