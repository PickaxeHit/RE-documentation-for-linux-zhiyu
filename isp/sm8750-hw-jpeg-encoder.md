# SM8750 硬件 JPEG 编码器（`qcom-jenc` v420）

SM8750 相机子系统内建独立的硬件 JPEG 编码引擎（JPEG v420 硬件架构）。在 `linux-zhiyu` 中，已通过独立的 V4L2 Mem2Mem 驱动（`qcom-jpeg.ko`）与运行期设备树叠加层（`sm8750_jpeg.dtbo`）在主线 Linux 上完成点亮，可直接对 IFE980 输出的线性 NV12 帧执行零 CPU 占用的硬件 JPEG 编码。

---

## 1. 设备树硬件资源（`sm8750_jpeg.dts`）

| 属性 | 值 | 说明 |
|---|---|---|
| 节点与兼容串 | `jpeg-encoder@ac25000`，`compatible = "qcom,sm8750-jenc"` | 位于 CAMSS MMIO 空间 |
| 寄存器区间 | `0x0ac25000`，长度 `0x1000` (4 KiB) | JPEG v420 控制与 FE/WE 寄存器 |
| 中断 | `GIC_SPI 0x1db`（边沿触发 `1`） | 帧编码完成与错误中断 |
| 电源域 | `camcc` GDSC（`<0x2fa 0>`） | 相机子系统公共电源域 |
| IOMMU / DMA | `apps_smmu` Stream ID `0x18a0`，`dma-coherent` | SMMU 一致性 DMA 映射 |

### 必需的 8 路时钟

| `clock-names` | 来源域 / 索引 | 说明 |
|---|---|---|
| `hf_axi` | `gcc` (`<0x29 7>`) | 高频 AXI 总线时钟 |
| `sf_axi` | `gcc` (`<0x29 8>`) | 辅助 AXI 总线时钟 |
| `core_ahb` | `camcc` (`<0x2fa 0>`) | CAMCC 核心 AHB |
| `fast_ahb` | `camcc` (`<0x2fa 1>`) | CAMCC 快速 AHB |
| `cnoc_nrt` | `camcc` (`<0x2fa 3>`) | 非实时 CNOC 配置总线 |
| `jpeg_src` | `camcc` (`<0x2fa 75>`) | JPEG 根时钟源（用于 `clk_set_rate` 设频） |
| `jpeg0` | `camcc` (`<0x2fa 73>`) | JPEG 核心时钟 0 |
| `jpeg1` | `camcc` (`<0x2fa 74>`) | JPEG 核心时钟 1 |

---

## 2. 驱动架构与无 OPP 表回退机制（`qcom_jenc_dev.c`）

- 驱动以标准 **V4L2 Mem2Mem** 设备注册（`qcom_jenc_v4l2.c` + `qcom_jenc_ops.c` + `qcom_jenc_hdr.c`），支持前端缩放/裁剪、硬件量化表与霍夫曼表配置及标准 JFIF/EXIF 头封装。
- **无 `operating-points-v2` 时的时钟回退**：
  - 在 DTBO 精简节点中未声明 `operating-points-v2` 时，`qcom_jpeg_opp_init()` 自动将 `jenc->has_opp = false` 并使用 `res->ref_clk_hz`。
  - 上电路径（`qcom_jpeg_clk_on()`）会直接对 `jpeg_src`（或 `jpeg`）调用 `clk_set_rate(jenc->jpeg_src_clk, jenc->res->ref_clk_hz)`，再 `clk_bulk_prepare_enable()` 使能全部 8 路时钟，避免因缺少 OPP 表导致探针或上电失败。

---

## 3. JPEG v420 核心控制位要点（`qcom_jenc_v420_hw_info.h`）

- **`HW_CAP`**：`BIT(0)` = 硬件编码能力，`BIT(1)` = 解码能力，`[6:4]` = 上采样能力，`[10:8]` = 下采样能力。
- **`RST_CMD`**：支持分域复位，包括 `FE_RESET (BIT(0))`、`WE_RESET (BIT(1))`、`ENCODER_RESET (BIT(4))`、`BLOCK_FORMATTER_RST (BIT(6))`、`SCALE_RESET (BIT(7))`、`REGISTER_RESET (BIT(13))`、`CORE_RESET (BIT(17))`、`DOMAIN_RESET (BIT(29))`。
- **`CORE_CFG`**：`FE_ENABLE (BIT(0))`、`WE_ENABLE (BIT(1))`、`ENC_ENABLE (BIT(4))`、`SCALE_ENABLE (BIT(7))`、`MODE (BIT(24))`、`CGC_DISABLE (BIT(31))`。
- **`CMD`**：`HW_START (BIT(0))`、`HW_STOP (BIT(1))`、读写队列清零 `CLR_RD/WR_PLN0..2_QUEUE`（`BIT(4..6)` / `BIT(8..10)`）以及 `APPLY_SWC_RD_PARAMS (BIT(11))`。
