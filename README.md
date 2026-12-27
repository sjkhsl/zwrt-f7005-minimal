# zwrt-f7005mv3-minimal

Minimal pure-upstream GitHub Actions build for **ZTE ZXHN F7005MV3** with [fxfall/ZWRT](https://github.com/fxfall/ZWRT) `next`.

- Target: `zte`
- Subtarget: `zx279133`
- Profile: `zte_f7005mv3` (`DEVICE_zte_f7005mv3`)
- Upstream branch: `next` (shallow clone; no source patches, no third-party feeds)
- Trigger: `workflow_dispatch` only
- Packages: upstream default + `luci-app-zte-pon`, `luci-i18n-base-zh-cn`, `luci-app-zte-iptv`, `zte-iptv-omcproxy`, `zte-iptv-msd`, plus verified `luci-i18n-zte-pon-zh-cn` / `luci-i18n-zte-iptv-zh-cn`
- Explicitly excluded: `mcfast`, proxy/flow splitting, zmesh, `zte-oc`, `zte-audit`

Artifacts: `*squashfs-sysupgrade.bin`, `*initramfs.itb`, `*.manifest`, `sha256sums`.
Release: automatic on successful build; optional `tag` input.

> Flashing a PON ONU is risky. Read upstream `docs/flashing/ttl-flash-f7005mv3.md` before flashing.
