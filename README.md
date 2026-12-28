# zwrt-f7005mv3-minimal

Minimal pure-upstream GitHub Actions build for **ZTE ZXHN F7005MV3** with [fxfall/ZWRT](https://github.com/fxfall/ZWRT) `next`, following the workflow guidance in [fxfall/ZWRT#269](https://github.com/fxfall/ZWRT/issues/269).

- Target: `zte`
- Subtarget: `zx279133`
- Profile: `zte_f7005mv3` (`DEVICE_zte_f7005mv3`)
- Config: [`configs/f7005mv3-minimal.config`](configs/f7005mv3-minimal.config)
- Workflow: [`.github/workflows/build-zwrt.yml`](.github/workflows/build-zwrt.yml)
- Upstream branch: `next` (shallow clone; no source patches, no third-party feeds)
- Trigger: `workflow_dispatch` only; optional `tag` input
- Runner: `ubuntu-24.04`; ccache + dl cache; `CONFIG_DEVEL=y` + `CONFIG_CCACHE=y`; `CCACHE_COMPILERCHECK=content`
- Packages: upstream default + `luci-app-zte-pon`, `luci-i18n-base-zh-cn`, `luci-app-zte-iptv`, `zte-iptv-omcproxy`, `zte-iptv-msd`, plus verified `luci-i18n-zte-pon-zh-cn` / `luci-i18n-zte-iptv-zh-cn`
- Explicitly excluded: `mcfast`, proxy/flow splitting (`luci-app-prism` / `luci-app-flowproxy`), zmesh, `zte-oc`, `zte-audit`

Artifacts: `*squashfs-sysupgrade.bin`, `*initramfs.itb`, `*.manifest`, `sha256sums`.
Release: automatic on successful build; tag defaults to `zwrt-f7005mv3-<date>-<upstream-sha>`; optional `tag` input overrides it.

> Flashing a PON ONU is risky. Read upstream `docs/flashing/ttl-flash-f7005mv3.md` before flashing.
