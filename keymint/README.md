# KeyMint 与 Android FBE 元数据加密解锁（主线 QCOMTEE）

`linux-zhiyu` 支持在不破坏原厂 Android `userdata` 分区的前提下，与 Android 共享同一块 UFS `userdata` 分区实现双启动（Linux 根文件系统位于未启用 fscrypt 策略的 `/data/linux`）。为了在主线 Linux initramfs 早期挂出 Android 的元数据加密卷，需要直接通过主线内核的 **QCOMTEE（MinkCom）** 接口与运行在 TrustZone 中的 `keymaster64` KeyMint TA 通信，恢复 100 字节的 ICE 硬件包裹临时密钥（ephemeral hardware-wrapped key）。

本协议逆向自 Lenovo TB378FC 原厂 Android Vendor HAL 的实际交互抓取，并已在 `linux-zhiyu/keymint/` 与 `initramfs-src/` 中以纯静态 AArch64 工具链实现。

---

## 1. 整体启动与解锁链路

由 initramfs 中的 `/libexec/metadata-root <userdata> <metadata> <target>` 编排执行，完整流程如下：

1. **只读挂载 `metadata` 分区**：按 `f2fs -o ro,norecovery`（回退 `ext4 -o ro,noload`）挂载，避免在未解锁前修改 Android 元数据状态。
2. **拉起两个 QCOMTEE 后台 Listener**：
   - `keymint-time`（`time_main.c` + `libtimeservice/atime.c`）：向 TEE 提供时间服务，打印 `TIME_LISTENER init=0` 表示就绪。
   - `keymint-rpmb --allow-write`（`rpmb_proxy.c`）：向 TEE 注册 RPMB 回调，打印 `READY RPMB listener` 表示就绪。
3. **调用 `keymint-recover`（`unlock_metadata.c`）**：
   - 读取 `metadata/vold/metadata_encryption/key/` 下的三个文件：`keymaster_key_blob`、`encrypted_key`、`secdiscardable`（严格校验 `16384` 字节）。
   - 与 `keymaster64` TA 通信，经 `BEGIN` → `UNWRAP` → `CONVERT` 输出 100 字节临时密钥至临时文件 `metadata.eph`（`umask 077`，权限 `0600`）。
4. **通过 `userdata-map create` 建立 Device-Mapper 映射**：
   - 将 100 字节密钥写入进程 Keyring，通过 `dm` 目标 `inlinecrypt-fbe` 创建 `/dev/mapper/android-data-root`，随后立即撤销 keyring 密钥并删除 `metadata.eph`、卸载 `metadata`。
5. **F2FS Checkpoint 安全校验与修复**：
   - 运行 `userdata-map check-writable /dev/mapper/android-data-root`，检测 F2FS checkpoint 标志位 `0x1818`。若存在 `CP_ERROR` / `CP_FSCK` 或 Android 挂起事务，则先对映射后的 dm 设备（绝不对密文裸分区）执行 `fsck.f2fs -f`。
6. **挂载 F2FS**：
   - 使用与 Android 兼容的参数挂载：`rw,noatime,inlinecrypt,nodiscard,barrier,fsync_mode=posix,background_gc=off,usrquota,grpquota,prjquota`，并做 best-effort 配额格式校验（`QFMT_VFS_V1`）。

---

## 2. QCOMTEE / MinkCom 对象解析链路

`unlock_metadata.c` 通过 `libminkadaptor` / `libqcomtee` 建立会话，对象获取顺序固定如下：

1. `MinkCom_getRootEnvObject(&root)`：获取 QCOMTEE 根环境对象。
2. `MinkCom_getClientEnvObject(root, &env)`：获取客户端环境对象。
3. `open_uid(env, 151, &app)`：打开 `IAppClient`（UID `151`）。
4. `resolve_app(app, "keymaster64", 11, &appobj)`：按名称解析已加载的 `keymaster64` TA 对象。
5. `open_uid(appobj, 150, &km)`：打开 KeyMint HAL 接口对象（UID `150`）。

后续所有 HAL 命令均通过 `Object_invoke(km, 0, args, ObjectCounts_pack(1, 1, 0, 0))` 发送字节缓冲：
- **请求帧头**：4 字节小端 `opcode` + CBOR Map 载荷。
- **响应帧头**：4 字节小端有符号 `int32_t status` + 4 字节小端 `uint32_t payload_length` + CBOR 载荷。

---

## 3. KMKD Blob 解析与 App ID 派生

### 3.1 `keymaster_key_blob`（QTI KMKD CBOR 格式）

原厂 `keymaster_key_blob` 是一个 5 元素 CBOR 数组（首字节 `0x85`）：

```text
[ magic (0x4b4d4b44 = "KMKD"), format, id, characteristics (bstr), key_data ]
```

其中第 4 项 `characteristics` 本身是一个 CBOR 编码的 Map；键为 `1` 的子 Map 保存硬件强制（hardware-enforced）Tag 集合。`unlock_metadata.c` 从中提取三个版本参数用于 `CONFIGURE`：

| KeyMint Tag | 十六进制值 | 含义 |
|---|---|---|
| `KM_TAG_OS_VERSION` | `0x300002c1` | 系统版本号（如 Android 版本编码） |
| `KM_TAG_OS_PATCHLEVEL` | `0x300002c2` | 系统安全补丁级别（YYYYMM） |
| `KM_TAG_VENDOR_PATCHLEVEL` | `0x300002ce` | Vendor 补丁级别（YYYYMMDD） |

> 这些数值仅作为 `CONFIGURE` 输入，TA 会对整块 Blob 进行密码学验签。

### 3.2 `APPLICATION_ID` 派生（`secdiscardable`）

Android `vold` 将 `secdiscardable`（固定 `16384` 字节）通过前缀填充做 SHA-512，生成 64 字节 `appid`：

```text
hash_input[0..127]     = "Android secdiscardable SHA512" (零填充至 128 字节)
hash_input[128..16511] = secdiscardable (16384 字节)
appid[0..63]           = SHA512(hash_input)
```

---

## 4. KeyMint HAL CBOR 命令序列与哨兵升级机制

| 步骤 | Opcode | CBOR 关键参数 | 说明 |
|---|---|---|---|
| 1. `SET_VERSION` | `0x3121` | `{11: 300}` | 声明 KeyMint 300（KeyMint 3.0）接口版本 |
| 2. `CONFIGURE` | `0x2116` | `{22: 4, 0x300002c1: os, 0x300002c2: patch, 0x300002ce: vendor, 0x30003a99: 0}` | 向 TA 上报系统与补丁版本 |
| 3. `BEGIN` | `0x310f` | `{22: 6, 0x20000004: 32, 0x20000006: 1, 0x300003eb: 128, 0x90000259: appid(64B), 0x900003e9: enc[0..11](12B nonce), 0x20000001: 1, 23: kek_blob}` | 启动 AES-GCM 解密操作，返回 Map 键 `34` 为 `operation` 句柄 |
| 3b. `UPGRADE`（条件触发） | `0x2114` | 当 `BEGIN` 返回 **`-62`（`KM_ERROR_KEY_REQUIRES_UPGRADE`）** 时触发 | 见下文哨兵版本策略 |
| 4. `UNWRAP` | `0x3111` | `{34: operation, 35: enc[12..end]}` | 解密 `encrypted_key` 密文体，返回 **250 字节** 长期硬件包裹密钥（`LT`） |
| 5. `CONVERT` | `0x311d` | `{23: lt(250B)}` | 将 250 字节长期包裹密钥转换为 **100 字节** 临时硬件包裹密钥（`ephemeral`），供 ICE 硬件引擎使用 |

### 哨兵 OS 版本升级机制（避免破坏 Android 密钥）

当 Android 侧升级系统版本后，TA 内部记录的防回滚版本号高于 Blob 中的 `os_version`，`BEGIN` 会返回 `-62`。此时 `unlock_metadata.c` 采取**内存态升级 + 哨兵版本号**策略：

1. 将 `v.os` 置为 `999999`（高于任何实际 Android 版本编码，同时 `patch` 与 `vendor` 保持 Blob 原值）。
2. 重新调用 `CONFIGURE`（`0x2116`）。
3. 发送 `UPGRADE`（`0x2114`，参数同 `BEGIN` 但不含 `0x20000001` 且 tag 计数为 `5`），获取升级后的新 Blob 仅保存在内存中（**不写回磁盘上的 `keymaster_key_blob`**）。
4. 使用内存中的新 Blob 重新执行 `BEGIN`（`0x310f`）。注意：TA 在执行 `UPGRADE` 期间仍可能发起 RPMB 写操作，因此 initramfs 需带 `--allow-write` 启动 RPMB 代理。

---

## 5. UFS RPMB 代理实现与安全约束（`rpmb_proxy.c`）

`rpmb_proxy.c` 通过 QCOMTEE `CRegisterListenerCBO` 接口为 TA 提供 RPMB 存储访问：

- **注册参数**：
  - Listener 注册对象：`IClientEnv_open(env, CRegisterListenerCBO_UID)`（UID `87`）。
  - 共享内存对象：`MinkCom_getMemoryObject(root, 20040, &mo)`（`20040` 字节）。
  - Listener ID：`0x2000`（RPMB Listener）。
- **请求头格式（`uint32_t h[6]`）**：
  - `h[0]`：命令类型，`0x102` = `READ`，`0x103` = `WRITE`。
  - `h[1]`：帧数（每帧 `512` 字节）。
  - `h[2]`：发送载荷长度（写操作为 `h[1] * 512`，读操作固定 `512`）。
  - `h[3]`：载荷相对共享内存起始的偏移。
  - `h[4]`：协议号（写操作必须校验为 `0x100`）。
  - `h[5]`：reliable write 帧数（写操作必须等于 `h[1]`）。
- **UFS BSG SCSI 传输**：
  - 目标设备：`/dev/bsg/0:0:0:49476`（UFS Well-Known RPMB LUN `0xC4` / `49476`）。
  - 使用 `SG_IO` 下发 SCSI `SECURITY PROTOCOL OUT (0xb5)` 与 `SECURITY PROTOCOL IN (0xa2)`。
  - **严格校验 RPMB 帧类型**（`frame[510..511]`）：读仅允许 `2`（读写计数器）或 `4`（读数据）；写仅允许全部帧类型为 `3`（认证写数据），并在写后下发 `result_request`（`[511] = 5`）再读回响应，校验响应类型为 `0x300` 且 `result == 0`。
  - **重试安全边界**：仅当读操作遇到 SCSI Unit Attention（`device_status == 2`, `sense_key == 6`, `ASC == 0x29`）时允许重试；**绝不对结果不明确的认证写操作重试**，防止破坏 RPMB 单调计数器。

---

## 6. ICE 硬件包裹密钥与 `dm` 映射（`userdata-map.c`）

获取 100 字节 `ephemeral` 密钥后，`userdata-map` 完成内核映射与文件系统保护：

1. **Keyring 注入**：
   - 调用 `add_key("logon", "zhiyu:metadata-root", key, 100, KEY_SPEC_PROCESS_KEYRING)`，随后 `explicit_bzero` 清零用户态缓冲。
2. **Device-Mapper 目标配置**：
   - 目标名：`/dev/mapper/android-data-root`，target 类型：`inlinecrypt-fbe`。
   - 表参数：
     ```text
     aes-xts-plain64 :100:logon:zhiyu:metadata-root 0 <userdata_dev> 0 3 sector_size:4096 iv_large_sectors keytype:hw-wrapped
     ```
   - 映射恢复（`DM_DEV_SUSPEND`）后立即通过 `KEYCTL_REVOKE` 撤销进程 keyring 中的密钥。
3. **F2FS Checkpoint 安全检查（`check-writable`）**：
   - 读取超级块（偏移 `1024` 或 `5120`，魔数 `0xf2f52010`），校验两个 checkpoint 区域的头尾 CRC32 与版本号，取最新有效 checkpoint 的 `flags`（偏移 `+132`）。
   - 若 `flags & 0x1818` 非零（包含 `CP_ERROR` / `CP_FSCK` 或 Android 挂起 checkpoint 事务），拒绝直接读写挂载并触发离线 `fsck.f2fs -f`，避免破坏 Android 侧回滚事务或导致 Android 拒绝启动。

---

## 7. 静态构建依赖（`keymint/build.sh`）

所有 initramfs 工具（`unlock_metadata` → `keymint-recover`、`rpmb_proxy` → `keymint-rpmb`、`time_listener` → `keymint-time`、`userdata-map`）均以 `-static` 静态链接编译，`stage-initramfs.sh` 会通过 `readelf` 强制校验无 `INTERP` 与 `NEEDED` 动态依赖。主要静态依赖库：
- `libminkadaptor.a`、`libqcomtee.a`、`libqcbor.a`（来自 `minkipc` 源码树与生成的 CBO IDL 头文件）
- `CListenerCBO.c`、`libtimeservice/atime.c`
- `libcrypto.a`（OpenSSL SHA-512，用于 `secdiscardable` 派生 `appid`）

---

## 8. 内核 `fscrypt` / `dm-inlinecrypt` 互操作补丁要点

在共享 `userdata` 分区上同时保证 Android 侧加密文件不被二次加密破坏，依赖内核补丁 `fscrypt: support Android wrapped-key metadata encryption interop`（`5cfedf233853`）：

- **新增 opt-in `inlinecrypt-fbe` DM 目标**：保留原厂 `fscrypt` 上下文，并对已加密的普通文件数据跳过元数据层二次加密。
- **跳过标记全链路传播**：该标记贯穿 `bio` 克隆（`block/bio.c`）与软件加密回退路径（`block/blk-crypto-fallback.c`），并在 F2FS 执行无密钥 GC（keyless GC）迁移原始密文块时保持不变。
- **兼容旧策略与只读检查**：提供显式特权 `wrappedkey_v0` 标识符模式以兼容既有 Android 策略，且只读检查 F2FS 时不意外激活已禁用的 checkpoint。
- **实机验证**：在 TB378FC 上通过 Android / Linux 双向读写往返、fs-verity 校验，以及在新 `userdata` 上无密钥 GC 迁移 `1022` 个数据块的完整性验证。
