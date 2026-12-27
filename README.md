# ZWRT-Actions

> **About（仓库简介）**
> Cloud-build ZWRT firmware for ZTE ZX279133 routers (G7615V2 / G7615AV5 / F7005MV3) with fwupdate OTA and signed userspace APK feeds.

本仓库由 `Kikoch/Openwrt-Actions` 于 2026-12-28 拆分而来，**只维护 ZWRT 三设备编译线**（上游 [`fxfall/ZWRT@next`](https://github.com/fxfall/ZWRT)）；PonWrt XG-040G-MD 已迁至 [`Kikoch/PonWrt-Actions`](https://github.com/Kikoch/PonWrt-Actions)。

设计原则：**源码定版、产物先校验后发布；内核与组件分层升级。** 编译成功不等于固件能用——`.config` 看着对，产物里可能根本没有目标设备的镜像。

## 分层升级模型

| 层 | 内容 | 触发 | 设备侧动作 |
|---|---|---|---|
| 基础固件 | 内核 + 开机必需模块 + `fwupdate` + `luci-app-fwupdate` + 稳定 APK 签名公钥 | 上游变更命中 `target/linux/`、`include/version.mk`、`include/kernel*`、`package/kernel/`、`toolchain/`、`rules.mk` 等内核/平台路径 | `fwupdate upgrade` 或 sysupgrade 整包升级（会重启） |
| 组件 APK | 纯用户态 APK，同签名、过滤所有 `kmod-*`/`kernel` 依赖 | 上游变更只涉及用户态包/feeds；每日 04:10 北京时间兜底刷新 | `apk update && apk upgrade`，不重启、不刷机 |

底座记录：`gh-pages:base/<device>.json` 保存每台设备基础固件实际使用的 `base_ref`、`revision`、`kernel_release`、`libc_version` 与 `core_libs`（`libustream` / `libopenssl` / `libmbedtls` / `libc` / `libubox` 等受保护基础库基线版本和 `provides` soname）。日更组件 APK 构建 checkout 到该 `base_ref`，只同步上游 feeds 与 `BASE..HEAD` 用户态 `package/` 变更，保证 APK 依赖链始终兼容已装内核。

**依赖库兼容性守门**（`scripts/apk-compat.py`）：受保护基础库本身不进 APK feed；用户态包若对受保护库施加版本约束、依赖底座未提供的 `so:*` soname，或依赖底座未装的 TLS 后端等同族库，全部剔除并记入 `excluded.txt`。

## 调度（北京时间）

| 时间 | UTC | Workflow | 作用 |
|---|---|---|---|
| 03:00 | `0 19 * * *` | `auto-track-zwrt-upstream.yml` | 追 `fxfall/ZWRT@next`：内核/平台变则三路派发基础固件，否则派发组件 APK |
| 04:10 | `10 20 * * *` | `daily-zwrt-packages.yml` | 三设备日更组件 APK（兜底刷新） |

**日更短路**：比对上游 HEAD 与 `gh-pages:packages/<device>/source.json` 的 `upstream_head`（同时校验 `base_ref`），一致则跳过整场编译；手动派发可用 `force=true` 强制重建。

基线 `refs/zwrt-next.last-built-ref` 由**构建/日更完整发布成功后**回写（`scripts/advance-zwrt-baseline.sh`），派发失败或编译失败都不推进，次日自动重试；三条 wrapper 的 `resolve` job 从该文件读取默认 pin，手动派发也不会跑旧 pin。

## 编译线

| # | Workflow | 设备 / SoC | 说明 |
|---|----------|-----------|------|
| 1 | `build-zwrt-g7615v2.yml` | ZTE ZXHN G7615V2 / ZX279133（联通 FTTR 主网关） | 含 zram / NPU-SQM；Wi-Fi 走原生 mt76；FTTR 下行接线由上游 DTS 原生提供，本地 patch 已删；网关现装 `kmod-bonding` / `kmod-leds-pwm` 已补入 |
| 2 | `build-zwrt-f7005mv3.yml` | ZTE ZXHN F7005MV3 / ZX279133（10G-EPON/XG-PON ONU） | 软件包集合除 Wi-Fi 外与线 1 完全一致；本机 `wifi=0` 无射频、无 wlan 分区 ⇒ **不带任何 Wi-Fi 组件**（反向断言）；分区布局不同（kernel 16M@`0x700000` + ubi 233M@`0x1700000`）；首刷走 `tftpboot` |
| 3 | `build-zwrt-g7615av5.yml` | ZTE ZXHN G7615AV5 / ZX279133（联通 FTTR 主网关） | 配置固化为 VM 实战完整 `.config`（353 包，不含 design 主题，默认 bootstrap）；板级 `DEVICE_PACKAGES` 自带 `zte-fttrd` + `luci-app-zte-fttr`；首刷串口 `loady`（initramfs.itb 必需） |

三条线共用 `_zwrt-build.yml`（`workflow_call`），薄 wrapper 只保留触发条件、dispatch 输入、pin 与设备差异参数；设备特有的 board patch 拆到 `scripts/board-patch-<device>.sh`。共用骨架不进任何 `push.paths`。

> **mesh / FTTR 能力矩阵**：G7615V2 选入 `zte-meshd` + `luci-app-zte-mesh`，FTTR 下联 OLT 由上游 78e5fc46 起 DTS 原生接线（`verify-zwrt-g7615v2.sh` §2c 正向断言）；F7005MV3 选入 mesh（纯 ONU、运行时默认 disabled），无 companion 下联节点；G7615AV5 由上游 profile `DEVICE_PACKAGES` 原生提供 mesh + FTTR。相关包只要无 `kmod-*` / `kernel` 依赖，都会自动进入同签名 `gh-pages:packages/<device>/packages.adb`。

## 产物层校验

`scripts/verify-firmware.sh` 在编译后、上传前执行，校验不过 → 不上传 artifact、不发 Release。各线通过专属入口调用，绝不直接引用共用实现：

| 线 | 专属入口 | 额外前置断言 |
|----|----------|--------------|
| 1 G7615V2 | `scripts/verify-zwrt-g7615v2.sh` | DTS 分区红线、initramfs 产物、companion lan1 SQM SSCH slot 映射、正向断言上游 DTS FTTR 原生接线与 `zte-fttrd` 包签名、LED swap 锚点 |
| 2 F7005MV3 | `scripts/verify-zwrt-f7005mv3.sh` | 分区红线（kernel `0x700000` / ubi `0x1700000` / 无 wlan-bbt 段）+ 反向断言 manifest 不含任何 Wi-Fi 组件 |
| 3 G7615AV5 | `scripts/verify-zwrt-g7615av5.sh` | 源码层断言（board.mk DEVICE_PACKAGES 四包 / 包目录 / DTS 五个 FTTR 属性 / `.config` 层）、initramfs 产物；委托共用实现做产物层校验 |

共用校验项：产物目录有可刷写镜像、`profiles.json` 含期望 profile、**有文件名含期望 profile 的镜像**、`supported_devices` 含期望板名、`*.manifest` 含全部关键包、禁止的 profile 未混入。`on.push.paths` 是 OR 语义，任何共用文件都不能写进 `push.paths`。

## fwupdate 在线升级与用户态 APK 源

三条线默认编入 `fwupdate` + `luci-app-fwupdate`，每次产物校验通过后自动发布 Release（tag `ZWRT_<device>_<REVISION>`，`release=no` 可关闭）：

- **固件升级**：Release 附带 `zwrt-zte-zx279133-<board>-<REVISION>.bin`，与 `*-squashfs-sysupgrade.itb` 字节完全一致，仅改名为 `fwupdate` 要求的 `-r<N>-<hash>.bin` 格式。设备端首次启动脚本把 `fwupdate.main.repo` 固化为 `Kikoch/ZWRT-Actions`、`device_match` 固化为板名下划线形式；LuCI「系统 → 固件升级」或 `fwupdate check / download / upgrade` 即可升级。
- **用户态 APK 源**：`https://kikoch.github.io/ZWRT-Actions/packages/<device>/packages.adb`。只收录不含 `kmod-*` / `kernel` 依赖的用户态 APK，剔除 `base-files`/`libc`/`libgcc`/`kernel` 核心包；默认 `=m` 扩展包包括 `luci-app-zte-ops`、`luci-app-zte-ip6-mtu`、`luci-app-flowproxy` 及中文 i18n。
- **签名锚**：APK 私钥存于仓库 Secret `APK_SIGNING_KEY`（P-256），公钥在 `configs/apk/public-key.pem` 并随每次固件编入设备 `/etc/apk/keys/public-key.pem`，`apk update && apk add/upgrade` 无需 `--allow-untrusted`。通用 OpenWrt/ImmortalWrt SNAPSHOT `distfeeds.list` 默认禁用（ABI 不兼容）。
- **专属 kmod 源（`all_kmods=yes`）**：新建 `refs/kmods/<device>.enabled` 即开启；自动追新读取该开关，发布到 `https://kikoch.github.io/ZWRT-Actions/kmod/<device>/packages.adb`（同签名、同 `vermagic`）。kmod 与当次内核强绑定，不能跨 vermagic 混装，也不能用 APK 升级 kernel 本体。

> 从 `Kikoch/Openwrt-Actions` 迁移而来、已刷旧固件的设备需手动改两处：`uci set fwupdate.main.repo='Kikoch/ZWRT-Actions'; uci commit fwupdate`，以及 `/etc/apk/repositories.d/customfeeds.list` 中的旧 URL 改为 `https://kikoch.github.io/ZWRT-Actions/...`。

## 仓库结构

```
├── .github/workflows/
│   ├── _zwrt-build.yml                 # 三线共用构建骨架 (workflow_call, 不进任何 paths)
│   ├── build-zwrt-g7615v2.yml          # 线 1
│   ├── build-zwrt-f7005mv3.yml         # 线 2
│   ├── build-zwrt-g7615av5.yml         # 线 3
│   ├── auto-track-zwrt-upstream.yml    # next 上游看门狗 (内核/组件分流)
│   └── daily-zwrt-packages.yml         # 三设备日更组件 APK
├── configs/
│   ├── apk/public-key.pem              # 与 Secret APK_SIGNING_KEY 配对
│   ├── zwrt-g7615v2/                   # extra.config + required-packages.txt
│   ├── zwrt-f7005mv3/
│   └── zwrt-g7615av5/
├── refs/
│   ├── zwrt-next.last-built-ref        # next 权威基线 (发布成功后回写)
│   └── kmods/                          # <device>.enabled 存在即开启专属 kmod 源
├── scripts/                            # 校验、board patch、APK/kmod feed、fwupdate 发布
├── README.md
└── LICENSE
```

## 分支

| 分支 | 内容 |
|---|---|
| `main` | 云编译配置、workflow、产物校验脚本 |
| `gh-pages` | 用户态 APK 源 `packages/<device>/packages.adb`、底座清单 `base/<device>.json`、可选专属 kmod 源 `kmod/<device>/packages.adb` + 签名公钥 |

## 使用说明

1. 改对应设备的 `.config` 并 push 到 main → 自动触发（或在 Actions 页手动 Run workflow）
2. 编译约 1.5~2.5 小时（命中 `dl/` / `ccache` 缓存会更快）
3. 产物校验通过后，在 run 页底部 **Artifacts** 下载固件目录；默认自动发布 Release 并刷新 `gh-pages`
4. 日常组件升级：`apk update && apk upgrade`；仅当上游内核/平台变更时才会出现新基础固件，用 `fwupdate upgrade` 整包升级

## 免责声明

ZWRT 是用于研究和开发的开源光猫固件项目。刷写固件或修改 PON 相关配置存在风险，可能导致设备无法启动、配置或设备数据丢失、PON 无法注册等问题。操作前请务必备份原厂固件及设备相关数据（逐机唯一的 `bosa` / `ri` 不可跨机恢复）。使用者应自行确保操作符合当地法律法规及运营商相关规定，请勿将本项目用于未经授权的网络接入、冒用或复制他人设备身份，或干扰运营商网络正常运行。因刷写、配置或使用本项目产生的设备故障、网络服务异常及其他后果，由使用者自行承担。PON 驱动和 LuCI 页面存在，不代表一定能通过你的运营商 OLT 注册。

## License

[MIT](LICENSE) © P3TERX（模板）
