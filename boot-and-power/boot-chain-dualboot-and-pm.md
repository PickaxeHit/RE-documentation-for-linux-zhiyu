# 启动链（ABL Sink DTB）、双启动槽位保护与深度休眠（s2idle）

本文记录 Lenovo TB378FC（SM8750P）在主线 Linux 启动链、Android/Linux 共享分区双启动、槽位保护（QSlotGuard）、关机充电以及 `s2idle` 深度休眠功耗优化中踩过的核心硬件与固件坑点。

---

## 1. ABL「Sink DTB」机制与板级身份校验

直接将主线编译出的 `.dtb` 打包进 `vendor_boot` 会被高通 **ABL** 拒绝并掉入 fastboot，原因有二：
1. ABL 启动时会把原厂 `dtbo.img` 中的设备树覆盖层合并到 `vendor_boot` DTB 上，覆盖层的 `__fixups__` 要求目标 DTB 必须具备匹配的 `__symbols__` 节点，而普通主线 DTB 不含这些符号。
2. ABL 严格校验根节点的 `qcom,msm-id` 与 `qcom,board-id`。

### 正确构建方式
- 使用 `build-erhai-abl-symbols.py` 将主线 DTB 包装为 **ABL overlay sink**，且主线 DTB 本身不能自带 `qcom,msm-id` / `qcom,board-id`（由工具从原厂 `vendor_boot` 基础 DTB 拷贝）。
- **TB378FC 身份索引**：必须指定 **`--identity-index 11`**（SM8750P v2，`qcom,msm-id = <0x27f 0x20000>`）；默认的 index 6 为一加机型，会被 Lenovo ABL 直接拒绝。
- **验证成功标志**：`__symbols__ = 2331`、`fixups coverage 91/91`、`abl_sink_layout: contained`。

---

## 2. 双启动、槽位保护（QSlotGuard）与关机充电

### 2.1 `zhiyu-boot-select`（initramfs 根选择）
- 常规启动时同时校验内核命令行中的 `zhiyu.kernel_id=<64位hex>` 与 bootconfig 中的 `zhiyu.vendor_id="<64位hex>"`，确保内核镜像、vendor_boot 与 NixOS generation 严格匹配。
- SD 卡救援模式优先选择 FHS `init`，并允许匹配任意可执行 NixOS generation。
- 所有对目标根文件系统的访问均使用 `openat2`（限制在挂载根内解析），防止 Nix Store 绝对符号链接逃逸到 initramfs，且全程只读不写盘。

### 2.2 `QSlotGuard`（`qsg`，A/B 槽位与 UFS Boot LUN 保护）
- 为防止主线 Linux 启动失败或切换异常导致 A/B 槽位回滚/变砖，项目集成自主编写的 Zig 工具 **[PickaxeHit/QSlotGuard](https://github.com/PickaxeHit/QSlotGuard)**：
  - 内核开启 **UFS BSG** 支持以操作 Boot LUN 管理接口。
  - initramfs 内置纯静态 `aarch64-linux-musl` 版 `qsg`；各发行版包与 NixOS 内置 `glibc` 版 `qsg` 及 `qsg-mark-successful.service` 在系统成功启动后标记当前槽位健康。

### 2.3 关机充电界面（`charger.c`）
- 在 initramfs 中检测到关机充电模式时运行轻量纯 C 充电界面：
  - 读取 `/sys/class/power_supply/qcom-battmgr-usb/online` 与 `qcom-battmgr-bat/capacity`。
  - 监听 `pmic_pwrkey` 输入事件（短按亮屏至少 `4000 ms`，长按 `1500 ms` 启动系统，拔线 `1000 ms` 后关机），在 8×16 控制台帧缓冲上以正方形像素绘制电量动画。

---

## 3. 深度休眠（`s2idle`）与互联总线功耗坑点

在 SM8750 主线移植中，能否真正进入低功耗 `s2idle` 且稳定唤醒，取决于以下五个关键修复：

### 3.1 禁用未绑定的 `QCE` 节点（解除 `sync_state` 死锁）
- 主线内核刻意不绑定高通加密引擎 `QCE`（因其与 TrustZone 固件共享）。但在 TB378FC 上，一个处于 `okay` 状态却永远没有驱动绑定的 `QCE` 节点会阻塞 **Aggre2** 与 **memory interconnect** provider 的 `sync_state` 回调，导致系统永远停留在开机时的全速带宽投票状态、无法降频省电。
- **修复**：在 `lenovo-zhiyu.dts` 中显式将 `QCE` 节点设为 `disabled`。

### 3.2 启用 SoCCP PAS 并等待 D3 状态释放互联投票
- 移植 `remoteproc: qcom` 的 SM8750 SoCCP 电源状态管理（`qcom,sm8750-soccp-pas`）并加载 Lenovo 原厂 SoCCP 固件。
- 驱动保留启动阶段的互联投票，直到 SoCCP 的 D-state 寄存器明确上报进入 **`D3`** 后再释放投票，解除另一处阻碍低功耗的互联锁定。

### 3.3 UFS 休眠带宽下限（DDR 路径 `1200 kB/s`）
- 释放全局启动投票后，若在 `s2idle` 期间将 UFS 互联带宽完全归零，设备唤醒不稳定；而全局维持高带宽又会抬高待机功耗（例如双路径 `819200 kB/s` 时 DDR 大部分时间停在 `547 MHz`）。
- **修复**：为 `ufs-qcom` 增加按路径独立配置休眠下限的 DT/驱动支持，将下限精确收敛为**仅在 DDR 路径保留 `1200 kB/s`**，实测通过 1 小时 `s2idle` RTC 定时唤醒循环且唤醒稳定。

### 3.4 防止误唤醒与休眠竞态
- **TSENS 温控中断**：将 SM8750 TSENS 温控 trip 中断移出系统唤醒路径（`thermal: qcom: tsens`），避免待机温度波动误唤醒。
- **UCSI Type-C**：在 suspend 期间冻结 `ucsi` connector change workqueue，防止休眠中触发并发通知。
- **FastRPC 与 `hexagonrpcd`**：内核 `misc: fastrpc` 在文件描述符关闭时释放挂起的调用者引用；用户态 `hexagonrpcd-adsp-*.service` 配置 `Conflicts=suspend.target`，休眠前退出。
- **ADSP 远端堆 `no-map`**：`adsp-rpc-remote-heap` 必须标记 `no-map` 移出 CMA（避免在启用 `CONFIG_DMA_DECLARE_COHERENT` 的内核上被错误注册为一致性 DMA 池）。
- **CPUfreq `schedutil`**：修复 `cpufreq` 使 `schedutil` 调速器能正常达到 Zhiyu 的 boost 频点，同时移除 DRM CRTC event worker 强制拉满 CPU 频率的逻辑。
