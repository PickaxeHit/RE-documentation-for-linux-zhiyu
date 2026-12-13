# 图形（Adreno 830v1）、显示（DPU / DP）与视频编解码（VPU 3.5 Iris）

本文记录 TB378FC（SM8750P）在主线 Linux 下的 GPU、显示面板、DisplayPort 外接输出及硬件视频编解码（Iris HFI Gen2）的关键逆向与适配要点。

---

## 1. GPU：Adreno 830v1（Turnip / Freedreno）

- **硬件标识**：SM8750P 搭载 **Adreno 830v1**，`chip_id = 0xffff44050001`。
- **内核侧演进**：
  - 在 Linux 7.3 移植阶段通过板级补丁补充 Adreno 830 寄存器表、型号检测与时钟门控。
  - 迁移至 Linux 7.4-rc6 时，上游主线已合入 Adreno 830 基础支持，板级提交中重叠的寄存器表与门控代码已清理删除。
- **用户态 Mesa（26.2.x Turnip / Freedreno）**：
  - 需在 `src/freedreno/common/freedreno_devices.py` 中补充 `GPUId(chip_id=0xffff44050001, name="Adreno (TM) 830v1")`。
  - 编译选项：`-Dgallium-drivers=freedreno -Dvulkan-drivers=freedreno -Dplatforms=wayland,x11 -Dgbm=enabled -Dllvm=disabled --wrap-mode=nodownload`。
  - **构建坑点**：部分发行版（如 Ubuntu）的 `libwayland-dev` 缺少 `wayland-egl-backend.pc`（要求版本 `>= 3`）与 `wayland-egl-backend.h`，需从 wayland 源码手动补齐。
  - **验证标志**：`vulkaninfo --summary` 报告 `Adreno (TM) 830v1` / `turnip Mesa driver`，桌面混成器使用硬件 GBM renderer。

---

## 2. 内屏显示（DPU Split-Video + Novatek NT36526）

TB378FC 屏幕采用双路 split-DSI video 模式，搭配 Novatek NT36526 面板与艾为 AW99706 背光驱动，主线适配中修复了四个关键问题：

1. **DPU 共享 CTL 跳过从通道重复 Kickoff（`drm/msm/dpu`）**：
   - 当 split-video DSI 接口的左右两半共享同一个硬件 CTL，且该 CTL 的 flush mask 已覆盖两侧接口时，在 slave encoder 上重复执行 kickoff/flush 会引发显示管线异常。修复后在共享 CTL 的 slave 侧跳过冗余 kickoff。
2. **面板避免重复 `sleep-off` 序列（`drm/panel: novatek-nt36526`）**：
   - 防止亮屏/恢复路径重复发送退出休眠指令导致闪烁或初始化失败。
3. **背光双路电流对齐（`backlight: aw99706`）**：
   - 对齐从属（slave）LED 通道的电流上限，避免左右/多串背光亮度不一致。
4. **CRTC Event Worker 功耗修复（`drm/msm`）**：
   - 避免每次帧同步事件都强制将 CPU 频率拉满至最高频。

---

## 3. DisplayPort（Type-C 外接显示与音频）

- **HBR3 链路速率**：在 `lenovo-zhiyu.dts` 中放开 DisplayPort **HBR3** 速率，支持高分辨率/高刷新率外接显示器。
- **DDC/CI 亮度控制（`drm/msm/dp`）**：修复 DP AUX I2C 传输时保留 `I2C STOP` 条件，并配置 udev/seat 权限使活跃桌面会话可直接调节外接显示器 DDC 亮度。
- **DP 音频与热插拔恢复**：
  - 独立立体声 DP 音频拓扑（`Zhiyu-vendorprops.m4`）与 jack-aware ALSA UCM 路由（确保 DP 热插拔不会破坏本机 `HiFi.conf`）。
  - 链路断开前先停止音频流（`drm/msm/dp: stop audio before disabling the main link`）；未插入外接显示器时延迟构建 DP 音频图，并允许链路未激活时执行 `PCM prepare`。

---

## 4. 硬件视频编解码：SM8750 VPU 3.5（`qcom/iris` HFI Gen2 + VA-API）

SM8750 使用 **VPU 3.5（Iris HFI Gen2）**。为了使 FFmpeg / mpv 通过 **VA-API**（逐帧同步驱动 V4L2 节点）实现零拷贝硬解与硬编，在 `drivers/media/platform/qcom/iris/` 完成了五项核心协议修复：

1. **强制关键帧（IDR）**：
   - 暴露 `V4L2_CID_MPEG_VIDEO_FORCE_KEY_FRAME`，映射到 HFI Gen2 `REQUEST_SYNC_FRAME` 属性，按需附加 sequence header，修复编码器中途请求 IDR 报 `-EINVAL` 中止会话的问题。
2. **解码顺序输出（Decode-Order Output）**：
   - 暴露 `V4L2_CID_MPEG_VIDEO_DEC_DISPLAY_DELAY` / `_ENABLE` 并映射到 `HFI_PROP_DECODE_ORDER_OUTPUT`，解决同步 VA-API 客户端在固件重排缓冲中死等的问题（未显式开启时保持固件默认行为）。
3. **非显示参考帧回收（`HFI_GEN2_PICTURE_NOSHOW`）**：
   - HFI Gen2 对隐藏参考帧（如 AV1 show_existing_frame 相关隐藏帧）标记 `HFI_GEN2_PICTURE_NOSHOW`。原驱动将其当作错误返回，导致与显示帧共享时间戳的 AV1 正常帧被客户端丢弃。修复后由驱动内部直接回收该 buffer。
4. **错误帧时间戳保留与 CAPTURE 队列扩容**：
   - 失败 buffer 保留固件时间戳以便用户态准确识别出错帧而非超时；将 HFI Gen2 解码器 CAPTURE 队列上限提升至 `DEFAULT_MAX_HOST_BUF_COUNT`（突破 vb2 默认 32 个限制，满足多线程帧解码需求）。
5. **10-bit 与 AV1 时钟定频**：
   - 修正 VPU 时钟频率估算以覆盖 10-bit 与 AV1 4K 解码带宽需求。

### 实机验证结果（TB378FC / SM8750 VPU 3.5）
- **解码**：FFmpeg VA-API 硬解 H.264 / HEVC / AV1（720p–4K）与软件解码**逐比特一致（bit-exact）**，4K HEVC 实测约 **340 fps**；`mpv` 支持 4K H.264 与 AV1 DMA-BUF 零拷贝播放。
- **编码**：H.264 与 HEVC 最高支持 4K，可按指定 GOP 准确生成 IDR 关键帧。
