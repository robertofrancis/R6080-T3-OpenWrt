# Measurements and incidents

Numbers below were measured on the author's R6080 during the December 2025 build and flash sequence. They are evidence for this hardware and workload, not promises for another unit or line.

## Image sizes

| Image | Size | Headroom under 7,733,248 B limit |
|---|---|---|
| Stock OpenWrt 25.12.6 sysupgrade | 6,095,115 B | about 1.64 MB |
| T2 ImageBuilder custom | 6,422,795 B | 1,310,453 B |
| T3 buildroot | 6,095,115 B | 1,638,133 B |
| T3 diet+busybox (running) | 6,095,115 B | about 1.64 MB, about 1.3 MB overlay free after flash |

WireGuard's measured cost was about 64 KB padded. The blocklist costs about 222 KB of flash and roughly 1.6 MB of RAM in dnsmasq.

## Memory

- Pre-diet T3 baseline after boot: MemAvailable about 13.1 MB.
- Diet+busybox after boot 1: about 20.9 MB. After boot 2: about 20.0 MB.
- zram: about 28.7 MB, lz4, swappiness 35, in active use under pressure.
- Sampler scripts after the no-MIPS16 busybox: about 0.1–0.3 seconds per run.
- A later health check at 9 days 13 hours uptime: load about 1.2/1.1/0.9, MemAvailable about 17.9 MB of 58.5 MB usable, conntrack 143 of 8192, WAN ping about 19 ms with zero loss. Sustained load above 1 under hard streaming remains the watch item on this CPU.

## Boot verification, diet+busybox flash

Two boots, both verified: tunnel and services back within minutes, both Wi-Fi bands up, WAN default route present, cake qdisc active, WireGuard handshake fresh, DNS resolving, dnsmasq/hostapd/crond/uhttpd alive, no OOM, sysctls applied (conntrack 8192, min_free 4096, swappiness 35). The uci-defaults script self-deleted after running, as designed.

## Incidents that shaped the design

**Package-index OOM.** Pulling apk indexes on 64 MiB exhausted memory and made the router unresponsive; recovery was a power cycle. A second attempt during a zram install rebooted the router mid-download. Standing rule since: no router-side package downloads at all. The custom image removes apk so the failure class is gone, not merely avoided.

**Sampler pile-up OOM.** Five per-minute samplers fired in the same second during evening streaming; memory bottomed out, dnsmasq was OOM-killed, hostapd errored, and the router rebooted. Fixes: staggered sampler start offsets, slower cadence for heavy samplers, retirement of two samplers, and `oom_score_adj` protection for dnsmasq and hostapd.

**Permissions image.** An image assembled on a filesystem that could not preserve ownership shipped `/etc` and `/usr` locked to non-root; daemons could not traverse. Same contents, different permissions, different boot. Build gates now check squashfs permissions and directory counts before hardware ever sees an image.

**DNS resolver stalls.** Benchmarking from the router, one popular privacy resolver stalled 1.6–5 seconds on every endpoint from this house, while another answered with zero stalls at 59–179 ms maximum. Resolver choice is path-dependent; measure locally. The current setup races two upstreams and takes the first answer, with the tradeoff, accepted knowingly, that both see the lookups.

**WAN ping is load-bearing.** Removing the firewall ping-accept rule during a hardening pass broke an external uptime monitor that pings the WAN address and produced a false "internet down" alert. Inventory dependents before removing any WAN-facing rule.
