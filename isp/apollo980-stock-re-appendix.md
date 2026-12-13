# 附录：TB378FC 原厂 Apollo980 静态反编译表与 `libcamera-zhiyu` 现状

本附录整理自 `research-sm8750-isp` 的原厂二进制逆向记录（`notes/08-stock-apollo980-re.md`、`SOURCES.md`）以及 `libcamera-zhiyu` 的同步与适配报告，便于后续继续拓展未启用的 IFE980 模块（如 `GTM133`、`BHIST181`、`RCS10`）或衔接 `libcamera` 硬件 IPA。

---

## 1. 原厂逆向基线与工具链要点

- **原厂固件基线**：`Lenovo/TB378FC_PRC/TB378FC:16/BP2A.250605.031.A3/ZUXOS_2.0.10.252_260731_PRC:user/release-keys`（Android 16）。
- **核心样本 ELF**：
  - `vendor_dlkm` 中的 `camera.ko`（保留完整符号：`cam_tfe980_hw_info`、`tfe980_top_common_reg`、`cam_ife_csid_980_ipp_reg_info` 等；属于 `ET_REL`，核对时以原始符号名与 section 相对偏移 `readelf -Ws` 为准）。
  - `libcamxhwlfrontend.so`（Apollo980 用户态前端，Ghidra image base = `0x100000`，ELF VA = Ghidra VA - `0x100000`）。
  - `libcamxcoreutils.so`（提供 `PacketBuilder::WriteRegRange` 与 `WriteDMI`）与 `libcamxcsl.so`（`CSLSubmit` 导出入口 `0x30360` → CFI 实现 `0x35cc0`）。
  - 传感器调校与模组参数库：`com.qti.tuned.zhiyu_ov13b10_txd_rear.bin`、`com.qti.tuned.zhiyu_gc08a8_sunwin_front.bin` 及同名 `com.qti.sensormodule.*.bin`。
  - 离线后端固件：`CAMERA_ICP.mbn`（ICP0 → IPE680）与 `CAMERA_ICP_1.mbn`（ICP1 → OFE），均为 Xtensa 架构。
- **PLT / GOT 核验坑点**：
  - GNU `objdump` 对 `libcamxhwlfrontend.so` 的部分 PLT 标签存在偏移。经 GOT slot 与 `.rela.plt` 核验：ELF `0x19ac18`（GOT `0x1a1d50`）为 `PacketBuilder::WriteRegRange`，ELF `0x19af18`（GOT `0x1a1e50`）为 `PacketBuilder::WriteDMI`。Ghidra 可基于导入重定位直接识别。

---

## 2. 原厂 `libcamxhwlfrontend.so` 模块与 CDM 写入表

下表汇总经 Ghidra 反编译及 `.data.rel.ro` vtable 恢复的 Apollo980 IQ/统计模块 `CreateCmdList` 写入序列（偏移均为相对 VFE 基址的 CDM 寄存器偏移，计数单位为 dword，DMI 长度为字节）：

| 模块 | ELF VA（Ghidra VA） | `CreateCmdList` 写入序列 | 备注 / 状态 |
|---|---|---|---|
| `BDS2Demosaic201` | `0xc3f40` (`0x1c3f40`) | `0x78f4`×1、`0x7760`×1、`0x7794`×1、`0x7768`×11、`0x78a0`×4；条件写 `0x78e4`×1 | 已在 FD 管线启用 |
| `CompDecomp20` | `0xce4e0` (`0x1ce4e0`) | Type 1 → `0x8d/0x8e`（BYPASS）；Type 2 → `0xe2/0xe3`（前端压扩）；Type `0x11` → `0x62/0x63`（FD 解压） | `0xe260` ↔ `0x6260` 互逆对已板端闭环 |
| `CC131` | `0xca8a0` (`0x1ca8a0`) | `0x65f4`×1、`0x6460`×1、`0x6468`×10（`PackIQRegisterSetting = 0x1cab80`） | 已 100% 闭合，列主序 `[G, B, R]` |
| `CST120` | `0xd1270` (`0x1d1270`) | `0x6ef4`×1、`0x6d60`×1、`0x6d68`×18（`PackIQRegisterSetting = 0x1d17c0`） | 已 100% 闭合，Q10 BT.601/709 |
| `GLUT160` | `0xd9c50` (`0x1d9c50`) | `0x6cf4`×1、`0x6b58`×3；DMI `0x6b08` sel `1/2/3` 各 `0x100` B（`Pack = 0x1da200`） | 已 100% 闭合，10-bit base + signed delta |
| `WB141` | `0xfbab0` (`0x1fbab0`) | `0xe1f4`×1、`0xe060`×1、`0xe068`×9（`Pack = 0x1fbd90`） | 仅作用于主全分辨率支路，FD 支路不经过 |
| `GTM133` | `0xea930` (`0x1ea930`) | `0x6658`×`0x107`；DMI `0x6608` sel `1` `0x800` B；动态更新 `0xeab90` 写 `0x6660`×1 | 候补高动态范围模块，待按需启用 |
| `BHIST181` | `0xc8650` / `0xc8b00` | 按 path `0x22`/`0x20`/`0x1c` 写 `0x61f4`/`0x5df4`/`0x55f4`、`0x25` dwords 及 DMI `4×0x800` B 或 `1×0x1000` B | 直方图统计模块，待按需启用 |
| `RCS10` | `0xf9c40` / `0xfa1c0` | 通过对象内保存的 path-dependent offset 选择目标写入 | 候选裁剪/缩放模块 |
| `MNDS23` / `CRC13` | `0x1f4180` / `0x1f4480` / `0x1f46d0` / `0x1cfff0` / `0x1d06a0` | Y：`0x6f60`/`0x7360`；C：`0x7160`/`0x7560` | 已 100% 闭合动态缩放与 4 档插值公式 |

---

## 3. 原厂 Android 实时抓取机制

- `camera.ko` 的 `cam_ife_mgr_prepare_hw_update` 校验并修补用户态提交的 command buffer，`cam_ife_mgr_config_hw` 通过 `cam_cdm_submit_bls` 提交给 CDM 硬件。
- 在板端 Android 运行态中，使用 uprobe/kprobe 脚本（`trace-camera.sh`）挂载 `WriteRegRange`、`WriteDMI` 与 `cam_vfe_bus_ver3_handle_vfe_out_done_bottom_half`，可直接捕获真实预览帧的全量寄存器写入序列（`frontend-registers.tsv`）与 Bus WM/MID/Packer 参数。
- 实机核验确认：`qcom,ife2@aca6000` 声明的 3 路 Bayer 时钟在 Linux 7.3.7 `include/dt-bindings/clock/qcom,sm8750-camcc.h` 中对应时钟 ID **`116`、`117`、`16`**；`camcc-sm8750.c` 的 CAMNOC RT 频率表上限为 `400 MHz`。

---

## 4. `libcamera-zhiyu` 适配现状（0.7.2 & 0.8.0）

目前 `PickaxeHit/libcamera-zhiyu` 同时维护 `0.7`（`simple` IPA）与 `0.8`（`softisp` IPA）两套对齐分支，在保留 ABI/SONAME 完全兼容的前提下已落地以下板级相机适配：

- **VCM 镜头与对焦（`OV13B10` + `DW9807`）**：
  - 统一由 `libipa AfContrast` 驱动，支持连续 AF（默认）、单次触发与手动 `LensPosition`，输出 AF 状态与 `FocusFoM`。
  - 通过标准 `CameraSensor` media ancillary link（DTS `lens-focus`）绑定镜头，取代旧的同 I2C 总线猜测逻辑；`Simple` 仅在流活跃期间持有 VCM，停流释放、重开重新下发位置，避免空载发热。
  - `OV13B10` 对焦参数：正常范围 `0..15`、默认 `2`、粗步 `1.0`、细步 `0.25`、`contrast_ratio = 0.95`、`skip_frames = 4`。
- **曝光与帧率控制**：
  - `OV13B10` 曝光余量 `8` 行、默认帧率 `15..30 fps`；`GC08A8` 曝光余量 `16` 行且跳过只读 `VBLANK` 写入。
  - AWB 统计跳过饱和像素；支持 YUYV pack shader 单路径输出与 EGL 资源按工作线程顺序释放（修复停流/错误时的 buffer 泄漏）。
- **向 IFE980 硬件 ISP 演进的衔接点**：
  - Hans 的上游 CAMSS handler v3 补丁序列已在 `v0.8.0` 净基线上验证可编过；随着 `qcom-camss` 的 IFE980 FD NV12、`LSC502`、`ABF451`、`CC131`、`GLUT160`、`AE_BG` 与 `TFEHAF10` CAF 统计均已通过 `msm_vfe2_pix` V4L2 控制暴露，后续可直接将 `libcamera` 3A 闭环从 Software ISP 切换至纯硬件 IFE980 后端。
