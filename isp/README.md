# Qualcomm SM8750 Spectra ISP（IFE980 / CSID980）逆向总览

本目录记录了在 Lenovo TB378FC（SM8750P）主线 Linux（`qcom-camss`）上从零逆向并点亮 **Spectra IFE980（`qcom,mc_tfe980`）硬件色彩管线、IQ 模块、3A 统计引擎（`AE_BG` + `TFEHAF10` CAF）以及硬件 JPEG 编码器（`qcom-jenc` v420）** 的完整技术结论。

---

## 1. 硬件拓扑与相机子系统实况

通过对 Lenovo 原厂设备树、原厂保留符号的 `camera.ko`、用户态 `libcamxhwlfrontend.so`（Apollo980 frontend）以及主线实机验证，确认 TB378FC 的相机硬件架构如下：

- **图像传感器**：
  - 后摄：`OV13B10`（4208×3120 `SGRBG10` 4-lane，30fps 全尺寸 / `2104×1560` 60fps binning）+ `DW9807` VCM 对焦马达，接入 `CSIPHY5` → `CSID2`。
  - 前摄：`GC08A8`（3264×2448 `SRGGB10` 4-lane），同样接入 `CSID2` / `IFE2`。
- **在线前端（CSID980 + MC_TFE980 / IFE980）**：
  - 原厂 DT 与 OnePlus SM8750 驱动一致表明完整 VFE 实例为 `qcom,mc_tfe980`。
  - **关键格式约束**：Android 驱动中主输出 `FULL`（Bus `WM 0`，基址 `0x0d00`）格式表**不包含**线性 `NV12`/`NV21`；而双客户端的 **`FD` 输出（Bus `WM 7/8`，基址 `0x1400`/`0x1500`）** 明确支持线性 `NV12`/`NV21` 直出，因此主线 Linux 硬件色彩通路选择 **`CSID2 IPP0 → IFE2 FD (WM 7/8)`**。
- **离线后端（ICP0 / ICP1）**：
  - `ICP0 → IPE680`（固件 `CAMERA_ICP.mbn`），`ICP1 → OFE`（固件 `CAMERA_ICP_1.mbn`，Xtensa 架构）。
  - TB378FC 原厂设备树中**不存在 BPS 节点**；直接通过在线 IFE980 FD 直出 NV12 无需加载任何 ICP 闭源固件，也不依赖私有 CRM / CDM / HFI 协议。
- **硬件 JPEG 编码器**：
  - `jpeg-encoder@ac25000`（`qcom,sm8750-jenc`，JPEG v420 硬件内核），已通过独立 V4L2 M2M 驱动 `qcom-jpeg.ko` 跑通。

---

## 2. 主线 `qcom-camss` 实机点亮矩阵

| 模块 / 通路 | 基址 / Write Master | 验证状态 | 说明 |
|---|---|---|---|
| **CSID980 IPP0 + IFE980 FD NV12** | `WM 7` (`0x1400`) / `WM 8` (`0x1500`) | 已量产验证 | 前后摄均支持动态缩放线性 NV12，零违规（`top=0x30 ipp=0x0 bus=0x0 overflow=0x0`） |
| **Bayer 前端（BPC/ABF 前置）** | `0xd000` / `0xd400` / `0xd800` | 已验证 | 完整写入后彻底清零 `IPP` 违规位 `0x1d` |
| **LSC502 镜头阴影校正** | `0xdc00`（DMI 双 bank） | 已验证 | `17×13` 4 通道 14-bit Q10 网格，4-subgrid 对齐，SOF 乒乓切换 |
| **ABF451 自适应双边降噪** | `0xd800`（DMI `inv_sigma`） | 已验证 | 64 项噪声表 + 16 字保边权重，高增益实测降噪 25%（Y）/ 12%（C） |
| **CompDecomp20 压扩对** | `0xe260`（压缩）↔ `0x6260`（解压） | 已验证 | 14-bit ↔ 10-bit 严格互逆，消除 BDS2 饱和与高光洋红 |
| **CC131 3×3 CCM + AWB** | `0x6460`（`[G, B, R]` 列主序） | 已验证 | 支持 Q7..Q10，单块同时承载 AWB 增益（最高 7.99×）与 CCM 及 `swap_rb` |
| **GLUT160 Gamma LUT** | `0x6b00`（DMI 双 bank） | 已验证 | 64 段 10-bit `base + signed delta` 折线，支持 SOF 动态更新 |
| **CST120 RGB→YUV** | `0x6d60` | 已验证 | Q10 BT.601 / BT.709，完整数学核验 |
| **MNDS23 / CRC13 动态缩放裁剪** | `0x6f60`/`0x7160` + `0x7360`/`0x7560` | 已验证 | Q21 步进 + 4 档插值编码，前后摄与 binning 模式全适配 |
| **AE_BG 硬件 3A 网格统计** | `0x5260` → `WM 10` (`PLAIN_64`) | 已验证 | `16×16` 网格 × `20 u32`（`[R, Gr, Gb, B, Y]` 非饱和+饱和） |
| **TFEHAF10 硬件 CAF 对焦统计** | `0x9300..0x9764` → `WM 22` (`0x2300`) | 已验证 | `4×3` 网格 × `24 u32`，彩条实测 `H1` 跃升 14× / `V1=0`，零违规 |
| **硬件 JPEG 编码器** | `0x0ac25000` (`qcom,sm8750-jenc`) | 已验证 | V4L2 M2M `qcom-jpeg.ko` + 运行期 DTBO |

---

## 3. 分文档导航

1. [IFE980 像素通路、FD NV12、动态缩放与复位机制](ife980-pipeline-and-fd-nv12.md)
2. [IFE980 IQ 模块、DMI 双缓冲与 V4L2 控制规范](ife980-iq-and-dmi.md)
3. [IFE980 硬件 3A 统计：AE_BG 与 TFEHAF10 CAF](ife980-3a-stats-ae-bg-and-caf.md)
4. [SM8750 硬件 JPEG 编码器（qcom-jenc v420）](sm8750-hw-jpeg-encoder.md)
5. [附录：原厂 Apollo980 反编译表与 libcamera-zhiyu 适配现状](apollo980-stock-re-appendix.md)
