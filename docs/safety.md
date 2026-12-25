# Safety, gates, and rollback

## Publication gates for a generic binary

The running image is a house variant. A public binary for other R6080 owners must clear all of these first:

1. Sanitized generic configuration: stock ISP DNS, PPPoE restored, SQM installed but disabled with tune-then-enable instructions, no baked blocklist, no personal config, passwords, keys, logs, tunnel endpoints, or house scripts. Standalone-improving mechanisms such as OOM protection may ship.
2. Secret scan clean and squashfs listing/permissions verified.
3. Board ID fixed so `sysupgrade -T` accepts the image without `--force`.
4. Two-boot hardware test of the exact generic binary, not a sibling build.
5. Owner read and approval of the exact published page.

The binary is published with that status stated in the README so owners can judge the risk themselves.

## Before flashing anything

- Config backup off-device, verified.
- Rollback kit assembled: stock sysupgrade image with verified hash, config backup, Ethernet cable, wired laptop with nmrpflash. The R6080 has a single flash bank; a bad image means nmrpflash or UART recovery.
- Stable power, wired connection, nobody depending on the connection.
- Image hash checked on the router, `sysupgrade -T` run before the real flash.
- Keep settings unless reprovisioning from zero is the intent; wiping settings removes Wi-Fi credentials, keys, and firewall rules.

## Rollback paths

- Boots with broken config: failsafe mode via the reset-button early-boot window, wired SSH, repair or restore backup.
- Boots but the custom image is at fault: sysupgrade back to the stock image and restore the config backup. Note stock images restore apk and PPPoE.
- Does not boot: nmrpflash the stock image over Ethernet from a laptop.

## Known limits, stated plainly

- 64 MiB RAM and 8 MiB flash are hard ceilings. Tailscale does not fit. Large DNS blocklists do not fit. Package management on-device is a hazard, not a feature.
- DNS-over-HTTPS to hardcoded IPs bypasses router DNS forcing.
- 10/100 Ethernet caps wired throughput regardless of Wi-Fi or SQM tuning.
- The mt76 radios have chronic quirks: band dropouts until wireless restart, first-start failures on the 5 GHz radio, and regulatory-domain sensitivity for UNII-3 channels.
- Sustained load above 1 under hard streaming is normal for this CPU and the main soak metric to watch.
