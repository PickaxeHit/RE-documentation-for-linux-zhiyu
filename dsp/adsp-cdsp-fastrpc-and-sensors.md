# ADSP / CDSP Remoteproc、FastRPC、Hexagon 传感器与音频

本文整理联想小新 Pad Pro GT 13（TB378FC / SM8750P）在主线 Linux 下对 **ADSP** 与 **CDSP** 的设备树保留内存布局、Remoteproc PAS 固件加载、FastRPC 非安全域配置、`hexagonrpcd` 服务策略、Hexagon SSC 传感器桥接（`sensord` / `sensh`），以及 ADSP AudioReach 音频与 AW88480 功放原生 ACF 的逆向与移植要点。

---

## 1. SM8750 ADSP 与 CDSP 设备树及保留内存布局

来源于实机提取并整理的主线设备树 `linux-zhiyu/dts/lenovo-zhiyu.dts`：

### 1.1 保留内存区域（`reserved-memory`）

| 节点 | 物理地址 | 大小 | 用途 |
|---|---|---|---|
| `cdsp@9d200000` | `0x9d200000` | `0x1900000` (25 MiB) | CDSP 主固件镜像区 |
| `q6-cdsp-dtb@9eb00000` | `0x9eb00000` | `0x80000` (512 KiB) | CDSP 设备树 Blob (`cdsp_dtb.mdt`) |
| `q6-adsp-dtb@9ed80000` | `0x9ed80000` | `0x80000` (512 KiB) | ADSP 设备树 Blob (`adsp_dtb.mdt`) |
| `adspslpi@9ee00000` | `0x9ee00000` | `0x3a80000` (58.5 MiB) | ADSP + SLPI（传感器岛）主固件镜像区 |
| `adsp-rpc-remote-heap` | 动态分配（`<= 4 GiB`，4 MiB 对齐） | `0xc00000` (12 MiB) | FastRPC 探针阶段整块移交给 ADSP 的远端堆 |

### 1.2 ADSP PAS（`remoteproc@6800000`）

- **Compatible**：`"qcom,sm8750-adsp-pas", "qcom,sm8550-adsp-pas"`
- **固件文件**：`qcom/sm8750/adsp.mdt`、`qcom/sm8750/adsp_dtb.mdt`（以及对应的 `.b00..b19` / `.b00..b02` 分段文件）
- **电源域**：`lcx`、`lmx`；**GLINK Edge**：`label = "lpass"`, `qcom,remote-pid = <0x02>`
- **两条核心 GLINK 通道**：
  1. `fastrpcglink-apps-dsp`（FastRPC）：`label = "adsp"`, `qcom,vmids = <0x16 0x25>`，挂载 `compute-cb@3..8`（共 6 个 SMMU context bank）。
  2. `adsp_apps`（GPR / AudioReach）：`qcom,domain = <0x02>`，承载 `qcom,q6apm`（`service@1`）与 `qcom,q6apm-lpass-dais`。

### 1.3 CDSP PAS（`remoteproc@32300000`）

- **Compatible**：`"qcom,sm8750-cdsp-pas", "qcom,sm8650-cdsp-pas"`
- **固件文件**：`qcom/sm8750/cdsp.mdt`、`qcom/sm8750/cdsp_dtb.mdt`
- **电源域**：`cx`、`mxc`、`nsp`（NSP 计算电源域）；**GLINK Edge**：`label = "cdsp"`, `qcom,remote-pid = <0x05>`
- **FastRPC 节点**：`qcom,glink-channels = "fastrpcglink-apps-dsp"`，`label = "cdsp"`，配置 `qcom,non-secure-domain`，暴露 **11 个 SMMU compute-cb**（`compute-cb@1..8`、`12..14`，覆盖 HVX/HMX DMA coherent 上下文）。
- **当前 CDSP 状态**：内核 PAS 固件加载与 `/dev/fastrpc-cdsp` 通道已在设备树打通；用户态暂未启用基于 CDSP 的视频后处理（打包脚本中 `-Dcdsp_vpp=disabled`）。

---

## 2. FastRPC 关键坑点与 `hexagonrpcd` 服务策略

### 2.1 `qcom,non-secure-domain` 必需属性

在主线 `qcom,fastrpc` 驱动中，如果 ADSP 或 CDSP 的 `fastrpc` 节点缺少 `qcom,non-secure-domain;` 属性，驱动会默认将其注册为安全域，**仅暴露 `/dev/fastrpc-adsp-secure`** 而不会创建普通的 `/dev/fastrpc-adsp` 设备节点，导致 `hexagonrpcd` 与 `sensh` 完全无法连接。在 `lenovo-zhiyu.dts` 中，ADSP 与 CDSP 节点均显式配置了 `qcom,non-secure-domain;`。

### 2.2 udev 权限规则（`90-fastrpc.rules`）

```udev
KERNEL=="fastrpc-*", SUBSYSTEM=="misc", GROUP="fastrpc", MODE="0660"
```

### 2.3 `hexagonrpcd` Systemd 单元与休眠策略

`linux-zhiyu-rootfs-builder/scripts/install-fastrpc-units.sh` 安装两个 ADSP 守护进程：

| 单元 | 命令参数 | 作用 |
|---|---|---|
| `hexagonrpcd-adsp-rootpd.service` | `-f /dev/fastrpc-adsp -d adsp` | ADSP Root PD 远程文件系统与服务代理 |
| `hexagonrpcd-adsp-sensorspd.service` | `-f /dev/fastrpc-adsp -d adsp -s` | ADSP Sensors PD（SSC）远程代理 |

关键约束：
- 两个服务均配置 `ConditionPathExists=!/dev/fastrpc-sdsp` 与 `ConditionPathExists=/dev/fastrpc-adsp`（SM8750 无独立 SDSP，传感器整合在 ADSP SLPI 内）。
- 均配置 **`Conflicts=suspend.target`**：在系统进入挂起前主动停止 `hexagonrpcd`，防止活跃的 FastRPC 会话阻塞或破坏深睡流程。

---

## 3. Hexagon SSC 传感器桥接（`sensord` + `sensh`）

TB378FC 的环境光（ALS）、加速度计、陀螺仪和霍尔磁吸保护套传感器均挂在 ADSP 的 Qualcomm SSC（Snapdragon Sensor Core）下，**不走内核 IIO 子系统**，而是采用与 Android HAL 一致的用户态 FastRPC → QMI / Protobuf 通路：

```text
ADSP SSC ──(FastRPC)──▶ hexagonrpcd-adsp-sensorspd
                             │
                             ▼ (QMI / Protobuf)
                           sensh  (含非唤醒补丁)
                             │
                             ▼ (stdout 流)
                        zhiyu-sensord
                         ├──▶ D-Bus: net.hadess.SensorProxy (ALS + 屏幕旋转)
                         └──▶ /dev/uinput: EV_SW / SW_LID (磁吸保护套合盖事件)
```

### 3.1 `sensh` 非唤醒补丁（`sensh-non-wakeup.patch`）

原始 `sensh` 在构造 `sns_client_request_msg__pm_config` 时将 `delivery_type` 硬编码为 `0`（`SNS_CLIENT_DELIVERY_WAKEUP`），导致连续传感器采样不断唤醒应用处理器（AP），破坏待机功耗。逆向确认 QMI/Protobuf 消息号 `513` 为连续流配置请求，补丁将其改为非唤醒投递：

```c
pm_config.client_proc_type = 1;
/* Continuous sensor data must not wake the application processor. */
pm_config.delivery_type = msg_id == 513 ? 1 : 0;
```

### 3.2 霍尔保护套协议（`sns_hall_event`）

`sensord.c` 中解码自 SSC 的霍尔传感器事件（Protobuf 消息号 `770`）：
- **Field 1**：`0 = FAR`（开盖），`1 = NEAR`（合盖）。
- **Field 2**：采样质量（`0 = unreliable`，`1..3 = valid`）。
- **语义差异**：Android HAL 层会对该浮点值做反转上报，而 SSC 原始的 `NEAR=1` 已经直接对应 Linux `input` 子系统的 `SW_LID`（`1 = closed`）。
- **桌面启动时序**：KDE / UPower 会在启动时缓存盖子开关（lid switch）的存在性，因此 `zhiyu-sensord.service` 使用 `Type=notify` 并声明 `Before=iio-sensor-proxy.service upower.service display-manager.service`，同时通过 `ExecStartPost=-/usr/bin/systemctl try-restart --no-block upower.service` 解决热重启后 UPower 持有旧 evdev fd 的问题。

### 3.3 服务依赖与模块预加载

`fastrpc` 驱动仅在特定机器 udev 事件时自动加载，`zhiyu-sensord.service` 通过 `ExecStartPre=-modprobe -q fastrpc` 与 `ExecStartPre=-modprobe -q uinput` 确保 `/dev/fastrpc-adsp` 和 `/dev/uinput` 在启动前就绪，并以软依赖（`Wants=` + `After=`）挂接 `hexagonrpcd-adsp-sensorspd.service`。

---

## 4. ADSP AudioReach 音频与 AW88480 功放原生 ACF

ADSP 负责整机音频 DSP（AudioReach / `q6apm`），在 TB378FC 上驱动四颗艾为 **AW88480** 智能功放与 WCD939x 编解码器。完整工作链需要四项资产：

1. **ADSP 固件**：`/lib/firmware/qcom/sm8750/adsp.mdt`（+ `adsp.b00..b19`）与 `adsp_dtb.mdt`（+ `adsp_dtb.b00..b02`）。由于内核早期初始化时尚未切根，需放入 initramfs 或在用户态手动向 `/sys/class/remoteproc/remoteproc0/state` 写入 `start` 拉起。
2. **AudioReach 拓扑（Topology）**：由 `Lenovo-TB378FC.m4` 结合 `audioreach-base`、`module_tdm.m4`、`module_mfc_cfg.m4` 经 `m4` 与 `alsatplg` 编译生成 `/usr/lib/firmware/qcom/sm8750/Lenovo-TB378FC-tplg.bin`。
3. **四路 AW88480 原生功放固件（`aw88480-native-music.acf`）**：
   - 从原厂 `aw882xx_acf.bin` 转换提取出 4 个通道的 Music 寄存器配置段（每个通道 106 对寄存器）。
   - 经逆向核验，原厂 ACF 中 4 个 Music 通道的二进制段位于偏移 **`672`、`1825`、`2978`、`4131`**，每段长度 **`488` 字节**，对应特征值 `r7 = 0xb000 + 0x111 * channel`（`channel = 0..3`）。
4. **ALSA UCM2 配置**：`/usr/share/alsa/ucm2/Qualcomm/sm8750/Lenovo-TB378FC/`（`Lenovo-TB378FC.conf`、`HiFi.conf`、`Mic75.conf`），配合 `q6core`、`snd-q6apm`、`snd-soc-aw88480`、`snd-soc-wcd939x`、`snd-soc-sc8280xp` 等模块注册声卡 `LenovoTB378FC`。
