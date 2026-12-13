# 仓库生态线索、上游参考与 Linux 7.4 全量板级补丁索引

本文汇总 `linux-zhiyu` 项目的关联仓库、跨项目上游逆向参考线索，以及从 Linux 7.3.7 迁移至 **Linux 7.4-rc6**（`938130acdec8`，基准 `v7.4-rc6` `292ac9b693fa`）的全部 **70 个内核板级补丁** 分类索引。

---

## 1. `linux-zhiyu` 项目仓库地图

| 仓库 | 定位 |
|---|---|
| [PickaxeHit/linux-zhiyu](https://github.com/PickaxeHit/linux-zhiyu) | 主构建与 BSP 工程（DTS、initramfs、KeyMint、sensors、AudioReach 拓扑/UCM、NixOS/Arch/Void/Debian/Fedora 打包与 CI） |
| [PickaxeHit/linux-kernel-zhiyu](https://github.com/PickaxeHit/linux-kernel-zhiyu) | TB378FC 主线内核源码树（7.3.7 / 7.4-rc6 + SM8750 板级补丁栈） |
| [PickaxeHit/libcamera-zhiyu](https://github.com/PickaxeHit/libcamera-zhiyu) | `libcamera` 0.7 / 0.8 适配（IFE980 硬件 ISP（`ife980_isp` + `AE_BG` 3A + `ife980_tnr` FIR-TNR/YUYV + `ife980_jpeg` 硬件 MJPEG）及 SoftISP 兼容分支） |
| [PickaxeHit/QSlotGuard](https://github.com/PickaxeHit/QSlotGuard) | Zig 编写的 UFS A/B 槽位与 Boot LUN 保护工具（`qsg`，musl 静态 initramfs + glibc 系统服务） |
| [PickaxeHit/linux-zhiyu-rootfs-builder](https://github.com/PickaxeHit/linux-zhiyu-rootfs-builder) | 发行版 Rootfs 构建脚本（含 `install-fastrpc-units.sh` 等） |
| [PickaxeHit/linux-zhiyu-pkgs](https://github.com/PickaxeHit/linux-zhiyu-pkgs) | 预编译 BSP 软件包仓库 |
| [PickaxeHit/RE-documentation-for-linux-zhiyu](https://github.com/PickaxeHit/RE-documentation-for-linux-zhiyu) | 本仓库：全栈逆向工程与硬件移植文档 |

---

## 2. 关键上游与社区参考线索

| 主题 | 参考来源 | 用途 / 核验结论 |
|---|---|---|
| SM8750 ISP 架构对照 | SM8650 IFE PIX/YUV/统计 RFC；SM8750/Eliza CAMSS v8 邮件系列 | 确认上游 SM8750 仅含 RAW 捕获；借 SM8650 RFC 对照 `GLUT160` 等相对偏移 |
| IFE680 硬件 NV12 参考 | [liuqin-fedora v0.2.0-beta.1](https://github.com/psych2090707/liuqin-fedora/tree/c6e64cda95cb507856b3a61f78294c08c8c2847f) | 680 `IPP→PIX` 硬件 NV12 工程参考（注：680 与 980 的 CSID IPP CFG0 与 IRQ mask 偏移不同） |
| SM8750 下游相机寄存器 | OnePlus SM8750 开源内核（`cam_tfe980.h`、`cam_ife_csid980.h`、`cam_vfe_bus_ver3.c`、`cam_vfe_top_ver4.c`、`cam_ife_csid_hw_ver2.c`） | 核对 `WM` 偏移、`PLAIN_64` 打包、CSID `PPP`/`RDI_0` 主从联动与 `VFE_TOP 0x2c` |
| SoCCP PAS 电源管理 | [yzddmr6/linux-sm8750-erhai `ea0d62a0`](https://github.com/yzddmr6/linux-sm8750-erhai/commit/ea0d62a0d22e6034f0f7b5d4c8e156ed20238cf7) | SM8750 SoCCP D3 电源状态轮询与启动互联投票释放 |
| ADSP 远端堆 `no-map` | [lore.kernel.org `20261015071511.977-5-jianping.li@oss.qualcomm.com`](https://lore.kernel.org/r/20261015071511.977-5-jianping.li@oss.qualcomm.com) | 避免 FastRPC Audio PD 远端堆被 `CONFIG_DMA_DECLARE_COHERENT` 误用 |
| libcamera CAMSS / SoftISP | Hans CAMSS handler v3；libcamera patchwork `series=6421`（LSC）；`libcamera-devel` 2026-12 GStreamer / GPU 讨论 | `v0.8.0` 净基线编译验证与后续硬件 IFE980 接入规划 |

---

## 3. Linux 7.3.7 → 7.4-rc6 迁移概况与全量 70 补丁分类索引

从 `v7.3.7`（`48bda57d`）迁移至 `v7.4-rc6`（`938130acdec8`）共整理 **70 个提交**（61 个直接重放、3 个语义适配、1 个由主线 Adreno 830 代码部分替代、新增 5 个 7.4 API 与板级作用域提交）：

### 板级基础与 7.4 适配（5 个）
- `zhiyu: port Lenovo TB378FC board support to Linux 7.4` / `zhiyu: build against v7.3.1`
- `zhiyu: use the 7.4 ASoC registration API and clean build diagnostics`
- `zhiyu: scope PCM mapping and slot power to the board`
- `zhiyu: scope clock retention and charger discovery to TB378FC`

### 相机、传感器与 VCM（10 个，不含后续 IFE980 FD/IQ/CAF 扩展）
- `media: camss: add SM8750 (Kaanapali) support` / `refuse to start a stream that cannot work`
- `media: i2c: ov13b10: support the Lenovo TB378FC module`
- `media: i2c: add the GalaxyCore GC08A8 front camera` / `adopt V4L2 subdevice client-info callbacks`
- `media: i2c: dw9807`: 5 项修复（驱动 TB378FC VCM、限位与防 PM 报错、关闭 subdev 断电、单次 suspend 禁共享供电、纯 runtime PM 供电且下电不强制归位）

### 视频编解码 Iris VPU 3.5（3 个）
- `media: iris: make HFI gen2 work with the VA-API backend`
- `media: iris: size the VPU clocks for AV1 decoding` / `for 10-bit decoding`

### 音频（ASoC / SoundWire / WCD939x / Type-C 音频 / DP 音频，29 个）
- 内置麦克风链路：VA/TX macro DMIC 与 WCD939x ADC 路由、SoundWire 通道与末口支持、codec-DMA 时钟投票与图启动顺序、`+18 dB` decimator、`q6apm-dai` 通道映射、重配前停共享采集图。
- Type-C 模拟耳机：`ucsi` 模拟音频附件方向、`wcd939x-usbss` 初始化、`wcd-clsh-v2` Class-H 保持、`wcd939x` 检出与播放稳定、SoundWire suspend/resume 恢复。
- DisplayPort 音频与 AW882xx 清理：`enable Zhiyu DisplayPort audio with jack recovery`、`defer DP graph setup while the connector is unplugged`、`drop the unused shared-reset profile helper`。

### 显示与背光（7 个）
- `drm/msm/dpu: skip duplicate CTL kickoff on shared split-video slave`
- `drm/panel: novatek-nt36526: avoid sending duplicate sleep-off sequence`
- `drm/msm: avoid forcing max CPU frequency for CRTC event worker`
- `drm/msm/dp`: 保留 DDC/CI `I2C STOP`、断链前停音频、允许非活跃链路 `PCM prepare`
- `backlight: aw99706: align slave LED current limit`

### 触控、手写笔与磁吸键盘（5 个）
- `nt36526e-thp`: 手写笔电量 `power_supply`、槽位校验与 `ABS_DISTANCE`、与面板同步上下电
- `lenovo_pogo_keyboard`: 磁吸键盘与触控板驱动、触控板 `autosleep` 策略控制

### 电源管理、休眠、存储、安全与无线（11 个）
- `fscrypt: support Android wrapped-key metadata encryption interop`（`inlinecrypt-fbe` + `wrappedkey_v0`）
- `remoteproc: qcom: backport SM8750 SoCCP power-state management`
- `scsi: ufs: qcom` + `dt-bindings`: 独立路径休眠互联带宽下限（DDR `1200 kB/s`）
- `thermal: qcom: tsens`: SM8750 温控 trip 移出唤醒路径
- `usb: typec: ucsi`: 休眠冻结 connector change work
- `misc: fastrpc`: 关闭时释放挂起 caller 引用
- `cpufreq`: 允许 `schedutil` 达到 boost 频率
- `bluetooth: btqca: use brh firmware for WCN7860` / `Use Enhanced Accept Synchronous Connection when supported`
