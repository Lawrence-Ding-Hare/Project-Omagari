# v1.1.0-AnyCam-v43 发布与防变砖校验说明

- **分支**：`@AlbertD_ver_AnyCam`
- **发布范围**：仅包含 **2 个公开模块**，**不包含任务 1「二瞬」（云端 M9）**。
- **适用机型与系统**：Xiaomi 15 Ultra（`xuanyuan`），HyperOS `OS4.0.5.0.XOACNXM` / `OS4.0.4.0.XOACNXM`（需已开启核心破解）。

## 发布资产与 SHA-256

| 模块 | 文件名 | 大小（Bytes） | SHA-256 |
| --- | --- | --- | --- |
| 相机 + AnyCam | `15U-Leica-Cam-1.1.0-AnyCam-v43.zip` | `458171473` | `f50854c60b26c004829dcbddae7da7f3013014219c9c3a91f993be1c91099ef0` |
| 相册公开版（无二瞬） | `15U-LeicaMoment-Gallery-r33-Public-OS4050.zip` | `171739714` | `52e654040e5b6242633aac301ea0b74958720cec5927d578d3dbbeef6f192717` |

内置相机 APK：`Camera-6.8-110-AnyCam-正式版-v43.apk`（`219,159,637` B，SHA-256 `62fa67fd93bfcae3fe79dd4a36a0085653d79a0a2a9edb00c0c5f81f62f82936`）。

## 主要更新（相对 `1.1.0` 基线）

- 新增独立 `AnyCam` Tab（`moduleIndex = 0x101`），与「徕卡一瞬」（`0x100`）完全隔离：
  - 内置 8/8 上游 v1.4.0 C++17 引擎与全部 30 个离线资产 + `profiles.bin`（`arri` 需外部 `.cube` LUT）。
  - 真实多摄 `m9v1` / `uw232` RAW10 管线 + 4 线程条带并行渲染（骁龙 8 Elite 实测：`m9` `830 ms`、`m240p` `751–869 ms`、`fuji` `1499 ms`、`oppo` `2775 ms`）。
  - 双层白平衡与原生专业模式刻度条（复用 `FragmentManuallyExtra` / `CombineSlideView` / `LR4/i` / `LR4/w`），主题色随 `B.z()` 动态跟随。
  - 60fps 原生硬件 `GL_TEXTURE_3D` 实时预览（`10–21 ms` 更新，亮度/色度去叠加防死黑与爆饱和，黑白/Acros/Mono 自动保持 100% 纯黑白）。
- 相册模块保持 `r33 Public (No Cloud)` 原包不变（**不含云端二瞬**）。

## 防变砖与完整性校验项

1. **最小改动审计**：相机模块相对 `1.1.0` 基线**仅改动 7 个文件**（`Camera-6.8.apk`、`common.sh`、`restore-on-boot.sh`、`camera-payload.sha256`、`private/profiles/camera-payload-4040.sha256`、`private/profiles/camera-payload-4050.sha256`、`module.prop`），其余 `system/odm/*`、`overlay-*`、`sepolicy.rule`、`stock-libraries.md5`、`customize.sh`、`service.sh` 字节级一致。
2. **硬编码校验同步**：`cfg_backup.sh` SHA-256 保持 `aded456a201b91c5e3e0e82f23dd57d0bf822ea4fbbcabd589e40177dd67c089` 不变；3 份 `camera-payload*.sha256` 全部 144 项（含 `4040` / `4050` `libmodule256mflzoomadapter.so`）校验一致。
3. **平滑升级兼容**：`common.sh` 与 `restore-on-boot.sh` 已同步更新 `PATCH_APK_SHA256` 为 `v43`，并将原 `1.1.0` APK 哈希（`98cf780f...`）加入 `camera_is_previous()`，避免旧版覆盖升级时误判为无关包。
4. **脚本与压缩包校验**：全部 `.sh` 与 `module.prop` 均为 LF 换行；已在真机 `/system/bin/sh -n` 通过语法检查；ZIP CRC 零错误；相册模块 11/11 `SHA256SUMS` 与 `module.sha` 校验一致。
