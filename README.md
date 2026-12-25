# Netgear R6080 — lean OpenWrt 25.12.6 firmware

Custom OpenWrt build for the Netgear R6080 (AC1000): MT7628AN,
64 MiB RAM, 8 MiB flash, dual-band Wi-Fi, 10/100 Ethernet.

**Intention:** free memory and flash on 8/64 hardware while keeping
the features that matter, so the router stays stable under a full
house load instead of running out of RAM:

- **zram compressed swap** (28 MB, lz4) via a kernel config change
  stock builds for this target do not ship.
- **SQM/cake** traffic shaping, installed and ready to tune.
- **WireGuard** kernel module, tools, and LuCI support.
- **Baked-in DNS blocklist** (3,634 ad/tracker domains, A and AAAA sinkholes).
- **Racing dual-provider DNS:** Quad9 secondary and Cloudflare asked
  together, first answer wins.
- **Forced DNS:** LAN port-53 redirected to the router and
  DNS-over-TLS (853) rejected, so hardcoded resolvers cannot walk
  around the blocklist. DNS-over-HTTPS on 443 remains a hole.
- **LuCI, IPv6, and PPPoE** kept; package manager removed on purpose.

## Download

- `r6080-t3-25.12.6-sysupgrade.bin` — 6,226,187 bytes,
  sha256 `117df9c2fe94a42fc091ea1f9a2706d7607d8637c47ca19b7f6f23e897ea18f1`
- For routers already running OpenWrt. Coming from stock Netgear
  firmware, install OpenWrt first via the
  [device wiki](https://openwrt.org/toh:netgear:r6080) (nmrpflash).
- Flash in LuCI: System → Backup / Flash Firmware, or `sysupgrade`.
  **Do not keep settings** coming from stock or a different build.
- Verify the sha256 before flashing. Keep a wired Ethernet
  connection and the stock image handy in case you need recovery
  (failsafe / nmrpflash, see the device wiki).

**Boot-test status, plainly:** the house variant of this build runs in
production and passed two clean boots at flash time. This exact generic
binary has not yet had its own two-boot hardware test. It is published
for owners who understand recovery (failsafe / nmrpflash) and accept
that risk; everyone else should build from the recipe or wait.

Deeper reading: [analysis](docs/analysis.md),
[measurements and incidents](docs/measurements.md),
[safety and rollback](docs/safety.md).

## First boot

> [!WARNING]
> First boot has open Wi-Fi and no root password. Set both
> immediately; until you do, anyone in radio range can
> administer the router.

1. Connect by Ethernet (preferred) or the open `OpenWrt` Wi-Fi,
   open `http://192.168.1.1`, set a root password and your Wi-Fi
   name/password immediately — until you do, anyone in radio range
   can administer the router.
2. Set your country code (Network → Wireless) and timezone
   (System → General Settings). An unset country code limits
   channels and transmit power.
3. **SQM/cake is installed but disabled.** Speed-test your line,
   set download/upload to ~90–95% of the measured rates, then
   enable it: Network → SQM QoS. Wrong rates are worse than no SQM.
4. **DNS is a dual-provider race with a baked-in blocklist.**
   **Quad9 secondary (149.112.112.112, 2620:fe::9) and Cloudflare
   (1.1.1.1, 2606:4700:4700::1111) are asked together
   (`all-servers`); first answer wins, and both providers see the
   lookups. A local ad/tracker blocklist (3,634 domains, A and AAAA sinkholes) in `/etc/dnsmasq.d` applies
   before anything goes upstream.**
### Changing the DNS race or providers

The race is dnsmasq `all-servers` with four upstream servers. To
change providers, edit the server list and restart dnsmasq. In LuCI:
Network → DHCP and DNS → General Settings, set **DNS forwardings**
to the providers you want, and keep **Query all available DNS
servers** enabled for racing, or disable it to use providers in
order instead of racing them.

By SSH, replace the list with your own providers, for example
Cloudflare only:

```
uci -q delete dhcp.@dnsmasq[0].server
uci add_list dhcp.@dnsmasq[0].server='1.1.1.1'
uci add_list dhcp.@dnsmasq[0].server='2606:4700:4700::1111'
uci commit dhcp
/etc/init.d/dnsmasq restart
```

To stop racing and use providers in listed order:

```
uci set dhcp.@dnsmasq[0].allservers='0'
uci commit dhcp
/etc/init.d/dnsmasq restart
```

To go back to your ISP's resolvers, remove the custom servers and
let the WAN lease supply DNS again:

```
uci -q delete dhcp.@dnsmasq[0].server
uci set dhcp.@dnsmasq[0].noresolv='0'
uci set dhcp.@dnsmasq[0].allservers='0'
uci commit dhcp
/etc/init.d/dnsmasq restart
```

**Blocked domains answer with the sinkhole (`0.0.0.0` / `::`), not
NXDOMAIN.** We tested NXDOMAIN answers on the house router and
clients retried harder, so the sinkhole stays.

**Forced DNS is on by default:** LAN DNS on port 53 is redirected
to this router and outbound DNS-over-TLS on port 853 is rejected.
Known limitation: an app using DNS-over-HTTPS on port 443 to a
hardcoded address bypasses both the forcing and the blocklist.
To turn forcing off:

```
uci delete firewall.dnsforce_lan4
uci delete firewall.dnsforce_lan6
uci delete firewall.block853_lan
uci commit firewall
/etc/init.d/firewall reload
```

The blocklist is separate from the race: it lives in
`/etc/dnsmasq.d/` and applies no matter which upstream providers
you choose. Remove a blocklist file and restart dnsmasq to disable
that list.

5. WireGuard is installed with no interface or keys. Create your
   own: Network → Interfaces → Add new interface → WireGuard.
6. PPPoE works out of the box: Network → Interfaces → wan →
   Protocol: PPPoE, enter your ISP credentials.
7. There is **no package manager**. Updates mean flashing a newer
   image. That is deliberate: on 8 MiB flash, installing packages
   fills the overlay and bricks the box.

## What was added

- **zram compressed swap** (28 MB, lz4, swappiness 35) — stock
  ramips/mt76x8 builds ship without kernel swap, so this required
  a kernel config change, not just a package.
- **SQM/cake** traffic shaping (disabled until you set your rates).
- **WireGuard** (kernel module, tools, LuCI protocol support).
- **PPPoE** (ppp + ppp-mod-pppoe + LuCI protocol support).
- **OOM protection**: a small service that shields dnsmasq, hostapd,
  and wpa_supplicant from the kernel out-of-memory killer.
- **Baked-in DNS blocklist and dual-provider DNS race**
  (Quad9 secondary + Cloudflare, `all-servers`, first answer wins;
  both providers see lookups). Blocklist files live in
  `files/etc/dnsmasq.d/` in this repo.
- Sysctl tuning: larger conntrack table (8192), minimum free
  memory reserve, 256 KB log ring.
- LuCI core (admin, network, status, system, firewall, SQM),
  IPv6, nftables firewall.

## What was stripped

- Package manager (`apk`) and LuCI package-manager /
  attended-sysupgrade apps — the image is the config.
- Debug filesystems (kernel debugfs, mac80211 debugfs).
- Unused queue disciplines (HTB, HFSC, TBF) — cake + ingress only.
- BusyBox applets: `vi`, `less`, `nc`, `traceroute`, `strings`,
  `ls --color`. BusyBox rebuilt without MIPS16 for speed.
- Already absent in stock OpenWrt for this target (not claimed as
  work here): USB, ext4/btrfs/f2fs/NFS, Bluetooth/CAN/NFC, UBI,
  ftrace, SCTP. SPI and GPIO stay — SPI is the flash, GPIO drives
  the LEDs and watchdog.

## Measured results (one deployment, evening house load)

~13 clients, two TVs streaming:

| | Stock baseline | This build |
|---|---|---|
| Free RAM after boot | ~13.1 MB | ~20.9 MB |
| Free RAM under load | ~7 MB (OOM kill) | 17.8–20 MB |
| CPU | — | ~90% idle |
| WAN latency | — | ~16 ms, 0% loss |
| Image size | — | 6,226,187 bytes (limit 7,733,248) |

zram sat unused under that load — it is headroom, not a crutch.
One house's numbers, not benchmarks; your line and client mix
will move them.

## Build it yourself

See [`docs/build.md`](docs/build.md): clone OpenWrt at the 25.12.6
tag, use [`config/seed.config`](config/seed.config) as `.config`,
`make defconfig`, build, then run the verification gates in
[`docs/verification.md`](docs/verification.md) before flashing.
One warning that matters: if you add a `files/` overlay, keep
directories at mode 755 and configs at 644 — a 770 directory baked
into the image stops non-root daemons from starting and the router
hangs with no Wi-Fi. Verify with an unsquashfs listing first.

## Notes

- Not affiliated with Netgear or the OpenWrt project.
- Not a reason to buy 8/64 hardware. For a new purchase, 16/128
  is the sensible minimum. This build is for a router you already own.
- No warranty. Flashing custom firmware can brick the device.
- Docs and scripts: MIT ([`LICENSE`](LICENSE)). OpenWrt and
  BusyBox: GPL-2.0.
