# Verification gates

Every gate exists because skipping it caused a real failure in the
reference deployment.

## Pre-flash (on the built image)

1. **Size**: sysupgrade image < 7,733,248 bytes, with headroom. Reference:
   6,226,187 (generic release) bytes.
2. **Squashfs permission listing**: extract/list the rootfs and confirm
   `/bin`, `/etc`, `/usr` are `drwxr-xr-x` (755) or `drwxr-sr-x` — never
   770/2750. A 770 `/etc` or `/usr` hangs boot with no SSID/LAN.
   ```sh
   unsquashfs -ll rootfs.squashfs | grep -E ' (bin|etc|usr)$'
   ```
   (Extract the squashfs from the sysupgrade image first, e.g. with
   `binwalk`/`dd` per the image layout, or list the staging root dir
   `build_dir/target-*/root-ramips` before image assembly — and re-check
   the final image, since staging umask can reintroduce 2750 dirs.)
3. **Module check**: only `sch_cake`/`sch_ingress` qdiscs present;
   no `sch_htb`/`sch_hfsc`/`sch_tbf` leftovers after kernel rebuilds.
4. **Preserved-set check**: confirm every config file you expect to
   survive sysupgrade is in the preserved set (`/etc/sysupgrade.conf`
   / `lib/upgrade/keep.d`). Overlay init scripts not in the preserved set
   silently vanish on upgrade — absence of a service after flash is not
   proof the boot hung.
5. **sha256** recorded locally and re-verified on-device after transfer.

## Flash

6. **Free RAM first**: stop non-essential services (cron, uhttpd, SQM),
   `sync; echo 3 > /proc/sys/vm/drop_caches`. The image is staged in
   tmpfs; a memory-tight transfer can OOM mid-sysupgrade.
7. **Wired recovery ready**: Ethernet cable, static-IP host, failsafe
   procedure known, stock image on hand. Nobody depending on the
   connection during the flash window.
8. `sysupgrade -T <image>` test first. Note: buildroot images may report
   an empty board id ("device not supported") while model matches
   `netgear,r6080`; only `--force` after verifying model/board manually.

## Post-flash

9. **Boot signal = SSID broadcast + LAN ping.** Nothing else counts.
10. **Two boots**: reboot once more and re-verify. Services enabled during
    first boot prove themselves on the second.
11. Verify: MemAvailable vs baseline, `/proc/swaps` shows zram lz4,
    `vm.swappiness`, SQM cake rates, DNS resolution, Wi-Fi stations,
    no OOM in `dmesg`, overlay free space.
12. **Soak under real load** (evening streaming) before declaring done.
    Kill criteria used in the reference deployment: MemAvailable < 12 MB
    at peak, any OOM, latency +5 ms vs baseline, Wi-Fi stalls,
    image > 7 MiB.
