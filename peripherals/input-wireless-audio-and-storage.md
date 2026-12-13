# 外设子系统逆向与移植：触控/手写笔、磁吸键盘、无线、音频与存储

本文整理 TB378FC（SM8750P）在主线 Linux 下的外设驱动逆向成果与硬件避坑清单。

---

## 1. 触控屏与手写笔（`nt36526e-thp`）

TB378FC 使用 Novatek `NT36526E` THP（Touch Host Processing）方案并支持联想主动式手写笔：

- **上报协议校验与多指槽位**：校验标准 Novatek 报文校验和；使用硬件 contact ID 映射到 Linux Input Type-B slot；接触面积与压力分开上报；息屏时主动释放所有活跃触点。
- **手写笔悬停距离与电量**：
  - 将 16-bit 原始手写笔采样映射至 `ABS_DISTANCE`（对外声明 `0..255` 8-bit 范围并对超界值做饱和截断）。
  - 通过内核 `power_supply` 子系统暴露手写笔电量。
- **电源时序与异常处理**：与显示面板严格同步触控上下电（先关 IRQ 再发固件休眠指令），并加入充电模式通知与 watchdog 帧自动恢复。

---

## 2. 磁吸 Pogo 键盘与触控板（`lenovo_pogo_keyboard`）

- **驱动与接口**：实现 `drivers/input/keyboard/lenovo_pogo_keyboard.c` 及 ABI 文档 `sysfs-driver-lenovo-pogo-keyboard`。
- **触控板自动休眠策略（MCU 协议逆向）**：
  - 原厂 MCU 在默认模式下会触发触控板激进自动休眠，影响桌面指针体验。
  - 驱动在**磁吸连接（attach）**、**亮屏（display enable）**与**固件重新初始化**时主动向 MCU 编程，使触控板在亮屏期间默认保持唤醒。
  - 将固件的 `autosleep` 开关与 `touchpad enable` 拆分为独立控制，并按原厂驱动方式严格校验 MCU 返回的命令回显；用户通过 sysfs 设定的策略在重连与唤醒后自动重放保留；息屏时继续由屏幕关闭 MCU 电源命令接管省电。

---

## 3. 无线与蓝牙（WCN7860 / `btaddr`）

- **Wi-Fi**：Qualcomm WCN7860，依赖原厂提取的 `board-2.bin` 与固件加载，注册为 `wlp1s0`。
- **蓝牙固件**：`bluetooth: btqca` 为 WCN7860 指定加载 **`brh`** 固件；开启 `Enhanced Accept Synchronous Connection` 以支持高音质语音链路。
- **原厂蓝牙 MAC 注入（`initramfs-src/src/btaddr.c`）**：
  - 设备原厂 WLAN 与蓝牙 MAC 地址存放在 Android `persist` 分区。WLAN 可直接通过 `ip link set` 写入，而蓝牙没有 netdev 且 initramfs 的 busybox 不含 `hcitool`/`btmgmt`。
  - `btaddr` 直接打开内核蓝牙管理套接字（`BTPROTO_HCI`, `HCI_CHANNEL_CONTROL = 3`），发送 **`MGMT_OP_SET_PUBLIC_ADDRESS (0x0039)`**（6 字节小端 MAC）写入 `hdev->public_addr`，驱动在下次上电时通过 `set_bdaddr` 回调应用，无需将单机 MAC 硬编码进设备树。

---

## 4. 音频子系统深化（WCD939x、Type-C 模拟耳机与内置麦克风）

在 [ADSP AudioReach 与 AW88480 功放文档](../dsp/adsp-cdsp-fastrpc-and-sensors.md#4-adsp-audioreach-音频与-aw88480-功放原生-acf) 基础上，内核驱动与拓扑还解决了以下高难度问题：

### 4.1 WCD939x MBHC 阈值与 Type-C 模拟耳机
- 设备树 `tb378fc-wcd939x` 必须补齐三条 MBHC 电压阈值（否则 codec 探针直接报错失败）：
  - `qcom,mbhc-buttons-vthreshold-microvolt = <75000 150000 237000 500000 500000 500000 500000 500000>;`
  - `qcom,mbhc-headset-vthreshold-microvolt = <1700000>;`
  - `qcom,mbhc-headphone-vthreshold-microvolt = <50000>;`
- **Type-C 模拟音频附件与耳麦**：
  - `ucsi` 处理模拟音频附件正反插方向与 partner 状态；`wcd939x-usbss` 对齐模拟音频初始化；`wcd-clsh-v2` 在立体声使能期间保留共享 Class-H 状态。
  - UCM 配置支持插入模拟耳机时仍保持外放扬声器可在混音器中手动切换。
- **SoundWire 休眠恢复**：`soundwire: qcom` 在 suspend 时等待链路断开并在 resume 时自动恢复。

### 4.2 内置麦克风采集链路（WCD939x → TX Macro → `q6apm`）
- **FE / BE 映射**：前端 `FRONTEND_DAI_MULTIMEDIA3`（`hw:0,2`），后端 `TX_CODEC_DMA_TX_3`（DAI ID **`120 = 0x78`**）。
- **SoundWire ADC 映射**：TB378FC 原生映射为 **`DP1/ch1 → DP3/ch1`** 与 **`DP2/ch1 → DP4/ch1`**；修复了 `soundwire: qcom` 允许使用最后一个 data port、`wcd939x-sdw` 上报真实通道数、`q6apm` 修正采集位宽、`lpass-tx-macro` 编程 DMIC 分频器、以及采集 decimator 增加 **`+18 dB`** 增益。
- **DSP 图启动顺序**：采集时必须先启动 device graph 并传入 codec-DMA mask，将采集 codec-DMA 子图运行在 frontend graph 内部；重配共享采集图前需先停止旧图；拓扑中 `STREAM_DEVICE_CAPTURE_MIXER` 必须位于流子图 `SectionGraph` 之前。

---

## 5. microSD 卡槽（`mmc@8804000`）与 SDR104

- **硬件坑点**：原厂/早期树中 `mmc@8804000` 缺少 `vreg_l9b_2p9`（`ldo9`, `2.96V = 0x2d2a80`）供电且 `cd-gpios` 中断不触发。
- **必需属性**：补齐 `ldo9` 供电、`broken-cd`、`no-sdio`、`no-mmc`、`qcom,uses-level-shifter`、`qcom,external-fb-clk` 以及实测 DLL 参数 `qcom,dll-hsr-list = <0x7442c 0x00 0x10 0x294106c0 0x80040868>`；并在 `lenovo-zhiyu.dts` 移除限速约束以解锁 **SDR104** 高速模式。
