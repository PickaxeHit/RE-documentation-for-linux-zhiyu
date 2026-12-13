# IFE980 像素通路、FD NV12、动态缩放与复位机制

本文记录 SM8750 `CSID980` + `IFE980`（`MC_TFE980`）从 RAW10 传感器输入到 `WM 7/8` 线性 NV12 输出的硬件 bring-up 根因、动态分辨率缩放公式及硬件复位机制。

---

## 1. 首帧点亮的五个关键根因（因果顺序）

在主线 `qcom-camss`（已具备 SM8750 RDI RAW 捕获）基础上，打通 `CSIPHY5 → CSID2 IPP0 → IFE2 FD → WM 7/8` 线性 NV12 依次排除了五个硬件阻塞点：

1. **CSID2 显式 IPP0 通路与中断位**：
   - 相比 IFE680（`liuqin`），CSID980 的 IPP `CFG0` 与 IRQ mask 偏移均已变化。
   - 必须为 CSID2 配置独立的 IPP0 media pad、RAW10 解包模式、IPP0 RUP/AUP（`BIT(0) | BIT(16)`），并在 `CSID_BUF_DONE_IRQ_MASK` 中使能 FD 合成完成中断位 **`BIT(3)`**（`BUF_DONE = 0x8`）。
2. **CAMNOC AXI 频率投票修正（避免 `-EBUSY`）**：
   - 将 FD 的 CAMNOC AXI 时钟投票按 **64-bit AXI 吞吐量**计算，同时保留 TFE 核心时钟的像素频率需求。此前按像素时钟直接投票会请求 `470 MHz` AXI，超过 `400 MHz` clock provider 上限导致 `STREAMON` 返回 `-EBUSY`。
3. **补齐 3 路未声明的 Bayer 时钟（避免写寄存器即刻硬重启）**：
   - 原厂设备树为 IFE2 声明了三路额外时钟：
     - `tfe_2_bayer_fast_ahb`
     - `tfe_2_bayer_clk`
     - `camnoc_rt_tfe_2_bayer_clk`
   - 若缺少这三路时钟，首次向 IFE980 Bayer/IQ 寄存器区写值会直接触发总线挂死与整机硬重启（且 `pstore` 为空）。补齐后 IPP SOF/EOF 正常触发。
4. **Bus Ver3 Write Master 上下文掩码（`CTXT_CFG = BIT(0)`）**：
   - 原厂描述符包含 `cntxt_cfg_except`，且 Bus Ver3 明确要求为启用的 WM 写入 context mask（单上下文写 `BIT(0)`）。未配置前 IPP 有 SOF/EOF 但 FD 永远无 `BUF_DONE`；在 writer 配置前设置 `WM 7` / `WM 8` 的 `CTXT_CFG = 1` 后首次成功出图。
5. **Bayer 前端完整初始化（消除 `IPP` 违规 `0x1d`）**：
   - 首帧时关流日志可见 `VFE TOP=0x4000030, IPP=0x1d`（在 `cam_tfe980.h` 中对应 `CLC_COMPDECOMP_BYPASS`）。随后补齐 `0xd000` / `0xd400`（含 `0xd48c = (H_in << 16) | W_in`）与 `0xd800` 寄存器组后，`IPP` 违规彻底清零（`top=0x30 ipp=0x0 bus=0x0 ccif=0x0 overflow=0x0`）。

---

## 2. FD 动态分辨率完整公式（MNDS23 + CRC13 + WM 7/8）

基于原厂 `libcamxhwlfrontend.so` 反编译（`0x1f4180`、`0x1f4480`、`0x1f46d0`、`0x1cfff0`、`0x1d06a0`）与板端实测验证。

设输入分辨率为 `(W_in, H_in)`，目标线性 NV12 输出为 `(W_out, H_out)`，色度平面尺寸 `W_c = W_out / 2`、`H_c = H_out / 2`。

### 2.1 对齐与尺寸约束

- `W_out`、`H_out` 均为偶数且 `H_out <= H_in`。
- 横向开启下采样并保留 4 像素滤波余量时，需满足 `W_out + 4 <= W_in`（纯下采样 `step >= 1.0`）。
- **256 字节对齐约束**：`WM 7/8` 的 `FRAME_INCR` 以 256 字节为单位（`>> 8`），且 UV 平面基址为 `base + stride * H_out`，因此 `stride * H_out` 与 `stride * (H_out / 2)` 必须为 256 的整数倍（如 `stride = ALIGN(W_out, 16)`；常见 `640×480`、`1280×960`、`1920×1080`、`1920×1440`、`2048×1536` 均满足）。

### 2.2 `MNDS23` 步进与插值档位编码（`0x1f4480`）

```c
static u32 mnds23_encode_step(u32 in_dim, u32 out_with_pad)
{
	/* Q21 定点步进：step = (in_dim / out_with_pad) * 2^21，占低 29 位 */
	u64 step = div_u64((u64)in_dim << 21, out_with_pad);
	u32 interp;

	if (step <= (16ULL << 21))
		interp = 3; /* 0xc0000000 */
	else if (step <= (32ULL << 21))
		interp = 2; /* 0x80000000 */
	else if (step <= (64ULL << 21))
		interp = 1; /* 0x40000000 */
	else
		interp = 0; /* 0x00000000 */

	return (interp << 30) | ((u32)step & 0x1fffffff);
}
```

### 2.3 Y 平面（`MNDS23 @ 0x6f60`、`CRC13 @ 0x7360`）

| 寄存器 | 计算公式 | `640×480` 核验值（输入 `4208×3120`） |
|---|---|---|
| `0x6f60` | `1`（enable） | `0x1` |
| `0x6f64` | `0x600`（H + V 下采样使能，bits `[10:9]`） | `0x600` |
| `0x6f68` | `((W_in - 1) << 16) \| (H_in - 1)` | `0x106f0c2f` |
| `0x6f6c` | `mnds23_encode_step(W_in, W_out + 4)` | `0xc0d117da`（`4208/644`） |
| `0x6f74` | `mnds23_encode_step(H_in, H_out)` | `0xc0d00000`（`3120/480`） |
| `0x7360` | `0xe01`（Y 裁剪使能） | `0xe01` |
| `0x7368` | `(0 << 16) \| (H_out - 1)`（V 裁剪 `[0, H_out-1]`） | `0x000001df` |
| `0x736c` | `(2 << 16) \| (W_out + 1)`（H 裁剪 `[2, W_out+1]`，左右各去 2 列） | `0x00020281` |

### 2.4 C 平面（`MNDS23 @ 0x7160`、`CRC13 @ 0x7560`）

| 寄存器 | 计算公式 | `640×480` 核验值（输入 `4208×3120`） |
|---|---|---|
| `0x7160` | `1`（enable） | `0x1` |
| `0x7164` | `0x600` | `0x600` |
| `0x7168` | `((W_in - 1) << 16) \| (H_in - 1)` | `0x106f0c2f` |
| `0x716c` | `mnds23_encode_step(W_in, W_c + 2)` | `0xc1a22fb4`（`4208/322`） |
| `0x7174` | `mnds23_encode_step(H_in, H_c)` | `0xc1a00000`（`3120/240`） |
| `0x7560` | `0x3e01`（FD 独立色度裁剪使能，`type == 0x11`） | `0x3e01` |
| `0x7568` | `(0 << 16) \| (H_c - 1)`（V 裁剪 `[0, H_c-1]`） | `0x000000ef` |
| `0x756c` | `(1 << 16) \| W_c`（H 裁剪 `[1, W_c]`，左右各去 1 列） | `0x00010140` |

> 切换传感器（如后摄 `OV13B10` ↔ 前摄 `GC08A8`）或切换 binning 模式（`4208×3120` ↔ `2104×1560`）时，`0x6f68`、`0x7168` 与 Bayer 前端尺寸寄存器 `0xd48c` 必须同步更新为新的 `(W_in, H_in)`。

### 2.5 Bus Write Master 7 / 8 联动参数

| Write Master | 基址 | `IMAGE_CFG_0` | `IMAGE_CFG_2` | `FRAME_INCR` | `IOVA` |
|---|---|---|---|---|---|
| `WM 7`（FD_Y） | `0x1400` | `(H_out << 16) \| W_out` | `stride` | `(stride * H_out) >> 8` | `base` |
| `WM 8`（FD_C） | `0x1500` | `((H_out / 2) << 16) \| W_out` | `stride` | `(stride * (H_out / 2)) >> 8` | `base + stride * H_out` |

> 注意 `WM 8` 的 `IMAGE_CFG_0` 宽度仍为 `W_out` 字节（UV 交错每对占 2 字节）。

---

## 3. VFE TOP ver4 硬件复位机制核查

通过反汇编 TB378FC 原厂 `camera.ko` 中的 `cam_vfe_top_ver4_reset`（`0xca0b0`，96 字节），并与 OnePlus SM8750 源码对照，确认：

- **VFE TOP ver4 已废弃 VFE 侧 `global_reset`**：尽管 `tfe980_top_common_reg` 结构体中保留了 `.global_reset_cmd = 0x7c`，但 `cam_vfe_top_ver4_reset` 函数体仅打印 `"Reset not supported"` 并直接返回 `0`，不写任何 VFE 寄存器。
- **正确的硬件清零与会话隔离依赖两条路径**：
  1. **CSID 级联复位（`camss-csid-980.c:csid_reset`）**：写 `CSID_RST_CFG (0xC) = RST_LOCATION (BIT(4)) | RST_MODE (BIT(0))`，触发 `CSID_RST_CMD (0x10) = SELECT_HW_RST | SELECT_IRQ_RST` 并等待 `INFO_RST_DONE`。同时在 `csid->ipp_linked` 为真时一并清理/使能 FD 完成中断位 `BIT(3)`。
  2. **IFE GDSC 电源域下电/上电**：关流时关闭包括 3 路 Bayer 时钟在内的全部 IFE 时钟，确保 GDSC 真正 power-collapse，再于下次开流重新上电清零所有内部寄存器、FIFO 与违规锁存位。
