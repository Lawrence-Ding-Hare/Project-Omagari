# AnyCam `v1.1.0-AnyCam-v52` 发布与校验说明

> **公开发布包严格不包含云端「二瞬 / Cloud M9」功能。**

## 1. 发布产物与 SHA-256 校验

| 文件名 | 大小 (Bytes) | SHA-256 |
|---|---:|---|
| `15U-Leica-Cam-1.1.0-AnyCam-v52.zip` | `458,180,869` | `e946fc8f31fd916b6b10a1b764ad80f081605c2f361098e315f07815f7d38bf3` |
| `15U-LeicaMoment-Gallery-r33-Public-OS4050.zip` | `171,739,714` | `52e654040e5b6242633aac301ea0b74958720cec5927d578d3dbbeef6f192717` |
| 内置 `Camera-6.8.apk`（`v52`） | `219,184,213` | `e1e4e97fe4e53874a443a80aa9fc32479892d977b3cc46c0dd016e937f31e70b` |
| APK 签名证书（锁定） | — | `82a1d1675307793a8be10571240cd9197f9c3fa123521e88705333e31658810f` |
| `libanycam_v2.so`（Build ID `d280e8a3...`） | `566,056` | 4×`0x4000` (16 KB 页对齐) |

- GitHub Release：https://github.com/Lawrence-Ding-Hare/Project-Omagari/releases/tag/v1.1.0-AnyCam-v52

## 2. 相比 `v43` 的改动汇总（`v44–v52`）

1. **签名锁与预览可靠性加固（`v44`）**：构建脚本强制校验签名 SHA-256（`82a1d167...`）；修复部分机型冷启动预览 LUT 未生效问题（`applyPreviewLut` 返回布尔状态、`LIu/t.f` 就绪检查、`.tmp → renameTo` 原子写入、最多 8 次重试）。
2. **`RCD-lite` 边缘导向去马赛克 + ISO 自适应 YCbCr 色度降噪（`v45`）**：替代 Malvar 5×5，抑制高频伪色/拉链纹及暗部彩噪，保持 `Y` 通道零模糊。
3. **富士白平衡偏移与配方保存 + 四摄/CCT 实时刷新（`v46`）**：内置「标准 / 氛围优先 / 白色优先」、4 个经典预设（`CC胶片 / NC复古 / NN日系 / Acros暖`）及最多 8 个自定义配方保存；预览 LUT 按 `phys_id` 切换对应 DCP、`|ΔCCT| > 300K` 自动重烘。
4. **荧光灯管零品红修复（`v47`）**：在 `core/m9v1_render.hpp` 加入 `clip_wb_highlights_strip`，仅针对 `G > 0.90` 满阱削顶高光平滑钳回中性白上限，消除白平衡放大造成的粉紫伪色（实拍 `magenta = 0.000%`）。
5. **`64³ (512×512)` 硬件预览 LUT + 外置资产覆盖目录（`v50`）**：`32³` 采样网格（8× 密度）三线性展开为 Xiaomi 原生支持的 `size=512` 硬件 LUT，切换耗时 `20–51 ms`；启动自动同步 `/sdcard/Android/data/com.android.camera/files/anycam/`（含 `profiles.bin`、引擎 `.bin` 与 `arri/LUTs/*.cube`），包内资产保留兜底。
6. **曝光基准实拍拟合（`v52`）**：基于「徕卡一瞬 M9」同曝光实拍两组基准图拟合 `baselineEv = clamp(-1.15 + log2Isp + 0.75 * log2Adrc, -1.20, 0.40)`，解决室内大白墙过亮（`v51` 曾偏亮 `+1.54 ~ +2.07 EV`）并保持大光比暗部支撑。

## 3. 防变砖审计

- 相对 `15U-Leica-Cam-1.1.0-AnyCam-v43.zip` 仅改动 **7 个文件**：`Camera-6.8.apk`、`common.sh`、`restore-on-boot.sh`、`camera-payload.sha256`、`private/profiles/camera-payload-4040.sha256`、`private/profiles/camera-payload-4050.sha256`、`module.prop`。
- `common.sh` 与 `restore-on-boot.sh` 的 `camera_is_previous()` 已前置加入 `v43` APK SHA-256（`62fa67fd...`）并保留 `1.1.0` 原版及全部历史 hash，支持无缝覆盖升级。
- ZIP CRC 校验 0 错误；所有 `.sh` 与 `module.prop` 均为 LF 换行符；已在真机 `/system/bin/sh -n` 通过语法检查（`SH_SYNTAX_OK`）。

## 4. 致谢

- 特别感谢 **`@Albert_D`** 在画质与体验改进建议、64³ 预览 LUT 与外置资产同步思路及测试反馈上的贡献。
