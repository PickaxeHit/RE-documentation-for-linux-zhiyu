# RE Documentation for linux-zhiyu

本仓库整理了面向 **联想小新 Pad Pro GT 13（Lenovo TB378FC / Qualcomm SM8750P）** 主线 Linux 移植项目（`linux-zhiyu`）的全栈逆向工程、寄存器实测、协议分析与工程避坑文档。所有寄存器偏移、位域语义、DMI 打包格式、QCOMTEE/MinkCom 协议、内核补丁与设备树约束均以实机硬件验证、原厂二进制反编译（`camera.ko`、`libcamxhwlfrontend.so`）或运行期抓取数据为准。

## 目标硬件基线

| 项目 | 规格 / 状态 |
|---|---|
| 设备型号 | Lenovo TB378FC（联想小新 Pad Pro GT 13） |
| SoC | Qualcomm SM8750P（`qcom,msm-id = <0x27f 0x20000>`，内核匹配 `qcom,sm8750`） |
| 相机与 ISP | 后摄 `OV13B10`（`SGRBG10` + `DW9807` VCM）；前摄 `GC08A8`（`SRGGB10`）；Spectra `CSID980` + `MC_TFE980 / IFE980`（FD 线性 NV12、`LSC502`、`ABF451`、`AE_BG`、`TFEHAF10` CAF）；硬件 JPEG `qcom,sm8750-jenc`（v420） |
| 图形与视频 | Adreno 830v1（`0xffff44050001`，Turnip/Freedreno）；DPU split-video + Novatek `NT36526`；DP HBR3；VPU 3.5 `qcom/iris` HFI Gen2（VA-API 4K H.264/HEVC/AV1） |
| 安全与双启动 | QCOMTEE / MinkCom + `keymaster64` KeyMint TA + UFS RPMB + ICE `inlinecrypt-fbe` 共享 `userdata` 双启动 + `QSlotGuard` |
| DSP 与音频 | ADSP PAS（AudioReach + 四路 `AW88480` + `WCD939x` + FastRPC + Hexagon SSC 传感器）；CDSP PAS（FastRPC 11× compute-cb）；SoCCP PAS（D3） |
| 外设 | `nt36526e-thp` 触控与主动手写笔；`lenovo_pogo_keyboard` 磁吸键盘/触控板；`WCN7860` Wi-Fi/蓝牙；`SDR104` microSD |

## 文档导航

### 1. Qualcomm ISP、硬件 JPEG 与 `libcamera`（[`isp/`](isp/)）
- [ISP 架构总览与实机点亮矩阵](isp/README.md)
- [IFE980 像素通路、FD NV12、动态缩放与复位机制](isp/ife980-pipeline-and-fd-nv12.md)
- [IFE980 IQ 模块、DMI 双缓冲与 V4L2 控制规范](isp/ife980-iq-and-dmi.md)
- [IFE980 硬件 3A 统计：AE_BG 与 TFEHAF10 CAF](isp/ife980-3a-stats-ae-bg-and-caf.md)
- [SM8750 硬件 JPEG 编码器（qcom-jenc v420）](isp/sm8750-hw-jpeg-encoder.md)
- [附录：原厂 Apollo980 反编译表与 libcamera-zhiyu 适配现状](isp/apollo980-stock-re-appendix.md)

### 2. KeyMint 与 Android FBE 共享分区解锁（[`keymint/`](keymint/)）
- [主线 Linux QCOMTEE KeyMint 解锁、RPMB 代理与 fscrypt 互操作架构](keymint/README.md)

### 3. ADSP / CDSP、FastRPC 与传感器（[`dsp/`](dsp/)）
- [ADSP / CDSP Remoteproc、FastRPC、Hexagon 传感器与 AudioReach 音频](dsp/adsp-cdsp-fastrpc-and-sensors.md)

### 4. 启动链、双启动与深度休眠（[`boot-and-power/`](boot-and-power/)）
- [ABL Sink DTB、QSlotGuard、关机充电与 s2idle 互联功耗避坑](boot-and-power/boot-chain-dualboot-and-pm.md)

### 5. 图形、显示与视频编解码（[`graphics-and-media/`](graphics-and-media/)）
- [Adreno 830v1 GPU、DPU/DP 显示与 Iris VPU 3.5 VA-API](graphics-and-media/gpu-display-and-vpu.md)

### 6. 外设子系统（[`peripherals/`](peripherals/)）
- [触控/手写笔、磁吸键盘触控板、WCN7860 无线、音频采集与 microSD](peripherals/input-wireless-audio-and-storage.md)

### 7. 仓库线索与全量内核补丁索引（[`references/`](references/)）
- [仓库生态地图、上游参考线索与 Linux 7.4 全量 70 补丁分类索引](references/repos-and-kernel-patch-index.md)

## 方法与声明

本文档面向硬件互操作与开源驱动开发，不包含任何原厂专有二进制固件或闭源库文件。文中的偏移、协议字段、补丁机制和实测数据均来源于在自有 TB378FC 硬件上进行的合法逆向分析、协议抓取及主线内核实测。
