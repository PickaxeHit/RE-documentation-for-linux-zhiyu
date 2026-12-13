# RE Documentation for linux-zhiyu

本仓库整理了面向 **联想小新 Pad Pro GT 13（Lenovo TB378FC / Qualcomm SM8750P）** 主线 Linux 移植项目（`linux-zhiyu`）的逆向工程、寄存器实测与协议分析文档。所有寄存器偏移、位域语义、DMI 打包格式、QCOMTEE/MinkCom 协议及设备树约束均以实机硬件验证、原厂二进制反编译（`camera.ko`、`libcamxhwlfrontend.so`）或运行期抓取数据为准。

## 目标硬件基线

| 项目 | 规格 / 状态 |
|---|---|
| 设备型号 | Lenovo TB378FC（联想小新 Pad Pro GT 13） |
| SoC | Qualcomm SM8750P（Snapdragon 8 Gen 3 / 8 Elite 平台家族，内核匹配 `qcom,sm8750`） |
| 相机传感器 | 后摄 `OV13B10`（4208×3120 `SGRBG10` 4-lane + `DW9807` VCM）；前摄 `GC08A8`（3264×2448 `SRGGB10` 4-lane） |
| 硬件 ISP / 后端 | Spectra `CSID980` + `MC_TFE980 / IFE980`（FD 线性 NV12、`AE_BG`、`TFEHAF10` CAF）；离线 `ICP0→IPE680` / `ICP1→OFE`；硬件 JPEG `qcom,sm8750-jenc`（v420） |
| 安全与存储 | QCOMTEE / MinkCom + `keymaster64` KeyMint TA + UFS RPMB + ICE 硬件包裹密钥（`dm` `inlinecrypt-fbe` 共享 `userdata` 双启动） |
| DSP 与传感器 | ADSP PAS（`remoteproc@6800000`，AudioReach + FastRPC + Hexagon SSC 传感器）；CDSP PAS（`remoteproc@32300000`，FastRPC 11× compute-cb） |

## 文档索引

### 1. Qualcomm ISP 与硬件编解码（[`isp/`](isp/)）

- [ISP 架构总览与相机拓扑](isp/README.md)：SM8750 Spectra IFE980、CSID980、FD NV12、ICP0/ICP1 及板端实测进展。
- [IFE980 像素通路、FD NV12、动态缩放与复位机制](isp/ife980-pipeline-and-fd-nv12.md)：CSID980 IPP0、CAMNOC AXI 投票、3 路 Bayer 时钟、Bus Ver3 `WM 7/8`、`MNDS23`/`CRC13` 动态缩放公式，以及 `cam_vfe_top_ver4_reset` 废弃后的正确复位路径。
- [IFE980 IQ 模块、DMI 双缓冲与 V4L2 控制规范](isp/ife980-iq-and-dmi.md)：`[G, B, R]` 内部通道顺序、Bayer 前端（`0xd000..0xd800`）、`LSC502`（`0xdc00`）、`ABF451`（`0xd800`）、`CompDecomp20` 压扩对（`0xe260` ↔ `0x6260`）、`WB141`、`CC131`（`0x6460`）、`GLUT160`（`0x6b00`）、`CST120`（`0x6d60`）。
- [IFE980 硬件 3A 统计：AE_BG 与 TFEHAF10 CAF](isp/ife980-3a-stats-ae-bg-and-caf.md)：`AE_BG`（`0x5260` → `WM 10`）`PLAIN_64` 打包根因与 16×16 网格布局；`TFEHAF10` CAF（`0x9300..0x9764` → `WM 22`）三道叠加门控的完整定位与 `4×3 × 24 u32` 输出验证。
- [SM8750 硬件 JPEG 编码器（qcom-jenc v420）](isp/sm8750-hw-jpeg-encoder.md)：`jpeg-encoder@ac25000` 设备树、8 路时钟、IOMMU 及 V4L2 M2M 驱动要点。

### 2. KeyMint 与 Android FBE 共享分区解锁（[`keymint/`](keymint/)）

- [主线 Linux QCOMTEE KeyMint 解锁与 RPMB 代理架构](keymint/README.md)：MinkCom 对象调用链、`keymaster64` CBOR 协议、KMKD Blob 解析与哨兵 OS 版本升级（`-62` → `999999`）、UFS BSG RPMB 代理安全约束、`inlinecrypt-fbe` 100 字节硬件包裹临时密钥挂载及 F2FS Checkpoint 保护。

### 3. ADSP / CDSP、FastRPC 与传感器子系统（[`dsp/`](dsp/)）

- [ADSP / CDSP Remoteproc、FastRPC、Hexagon 传感器与音频](dsp/adsp-cdsp-fastrpc-and-sensors.md)：SM8750 ADSP/CDSP 保留内存与固件布局、`qcom,non-secure-domain` 约束、`hexagonrpcd` `rootpd`/`sensorspd` 服务与休眠策略、`sensord` + `sensh`（D-Bus `SensorProxy`、霍尔保护套 `SW_LID`、`delivery_type=1` 非唤醒补丁），以及 ADSP AudioReach 拓扑与四路 AW88480 功放原生 ACF 转换。

## 相关仓库

- 主工程与内核构建：[PickaxeHit/linux-zhiyu](https://github.com/PickaxeHit/linux-zhiyu)
- 主线内核源码树：[PickaxeHit/linux-kernel-zhiyu](https://github.com/PickaxeHit/linux-kernel-zhiyu)
- 相机用户态适配：[PickaxeHit/libcamera-zhiyu](https://github.com/PickaxeHit/libcamera-zhiyu)
- Rootfs 构建脚本：[PickaxeHit/linux-zhiyu-rootfs-builder](https://github.com/PickaxeHit/linux-zhiyu-rootfs-builder)

## 方法与声明

本文档面向硬件互操作与开源驱动开发，不包含任何原厂专有二进制固件或闭源库文件。文中的偏移、协议字段和配置值均来源于在自有 TB378FC 硬件上进行的合法逆向分析、协议抓取及主线内核实测。
