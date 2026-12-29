# zwrt-f7005-minimal

纯上游 GitHub Actions 双机型极简光猫固件构建：**ZTE ZXHN F7005MV3 / F7005TV3**，上游 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) `next`。

- Target: `zte`
- Subtarget: `zx279133`
- Profiles:
  - `F7005MV3` -> `zte_f7005mv3`
  - `F7005TV3` -> `zte_f7005tv3`
- Configs: [`configs/f7005mv3.config`](configs/f7005mv3.config)、[`configs/f7005tv3.config`](configs/f7005tv3.config)
- Workflow: [`.github/workflows/build-zwrt.yml`](.github/workflows/build-zwrt.yml)
- Trigger: `workflow_dispatch` only
  - `device`: `all` / `F7005MV3` / `F7005TV3`（默认 `all`）
  - `tag`: 可选 Release 标签后缀（追加到自动 tag 后）
- Runner: `ubuntu-24.04`；每次按矩阵单机型编译，不启用 `TARGET_MULTI_PROFILE`；ccache + dl 缓存
- 上游源码：浅克隆 `next`，只执行上游 feeds；不引入第三方 feeds
- 主题：固定 Tag 引入 `luci-theme-aurora@v1.4.0` 与 `luci-app-aurora-config@v1.2.5`，默认 LuCI 主题设为 Aurora，保留 bootstrap 兜底
- 首次开机：`files/etc/uci-defaults/zzz-custom-defaults` 将主机名设为机型名（`F7005MV3` / `F7005TV3`），并设置 `luci.main.mediaurlbase=/luci-static/aurora`；执行成功后自动移除
- 精确移除：WireGuard 用户态（`wireguard-tools` / `luci-proto-wireguard` / `rpcd-mod-wireguard`）与 SQM（`npu-qos` / `sqm-npu-policy` / `luci-app-zte-sqm`）；保留 `kmod-wireguard`
- 基础包：`luci-app-zte-pon`、`luci-i18n-base-zh-cn`、`luci-app-zte-iptv`、`zte-iptv-omcproxy`、`zte-iptv-msd`、`luci-i18n-zte-pon-zh-cn`、`luci-i18n-zte-iptv-zh-cn`
- 显式排除：`mcfast`、`luci-app-prism`、`luci-app-flowproxy`、zmesh、`zte-oc`、`zte-audit`

构建产物重命名规则（`BUILD_DATE` 为 `YYYYMMDD`，`SHORT_SHA` 为上游 ZWRT 短 commit）：

- `${MODEL}-${BUILD_DATE}-${SHORT_SHA}-squashfs-sysupgrade.bin`
- `${MODEL}-${BUILD_DATE}-${SHORT_SHA}-initramfs.itb`
- `${MODEL}-${BUILD_DATE}-${SHORT_SHA}.manifest`
- `${MODEL}-${BUILD_DATE}-${SHORT_SHA}-factory.bin`（若上游产出）
- `${MODEL}-${BUILD_DATE}-${SHORT_SHA}-sha256sums.txt`

Artifact 与 Release 中不再保留 `zwrt` / `immortalwrt` 文件名；Release tag 自动为 `zwrt-f7005-<date>-<sha>`，可用 `tag` 输入加后缀。

> 刷机有风险。F7005MV3 首次刷写需按上游 `docs/flashing/ttl-flash-f7005mv3.md` 操作；F7005TV3 见 `docs/flashing/ttl-flash-f7005tv3.md`。
