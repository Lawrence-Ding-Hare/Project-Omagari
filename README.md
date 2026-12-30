# Project Omagari

### Xiaomi 15 Ultra · 徕卡一瞬 & AnyCam 独立引擎

小米 15 Ultra（`xuanyuan`）的徕卡一瞬相机移植适配与 **AnyCam** 独立多品牌色彩引擎项目，包含徕卡一瞬（M9 / M3 / M10-R）、AnyCam 8 机身色彩引擎（实时 3D LUT 预览 + 原生双层白平衡刻度条）、拍摄调色盘及配套相册公开版。每个发布版均标明适用的系统和模块范围。

> **云端 M9 二瞬相关内容仅供学习参考，公开发布包不包含二瞬。**

## 当前最新正式版（`v1.1.0-AnyCam-v52`）

适用于国行 **HyperOS `OS4.0.5.0.XOACNXM` / `OS4.0.4.0.XOACNXM`**（需已开启核心破解），分支：[`@AlbertD_ver_AnyCam`](https://github.com/Lawrence-Ding-Hare/Project-Omagari/tree/@AlbertD_ver_AnyCam) · [最新发布与下载](https://github.com/Lawrence-Ding-Hare/Project-Omagari/releases/latest)

本版仅包含以下 **2 个模块 ZIP**（不含云端二瞬）：

- **`15U-Leica-Cam-1.1.0-AnyCam-v52.zip`**（`458,180,869` B）：
  - 在 `1.1.0` 徕卡一瞬基线上集成独立 **`AnyCam`** 模式（`moduleIndex = 0x101`），与「徕卡一瞬」（`0x100`）完全隔离：
    - 内置 **8/8** 上游 v1.4.0 C++17 色彩引擎与 30 个离线资产 + `profiles.bin`（`M9`、`M10-R`、`M240`、富士 `X100VI` 20 种胶片模拟、哈苏 `X2D II` 6 种、OPPO `X9/X8/X7 Ultra`、FotuFilm 44 款胶片、`ARRI LogC3` 需外部 `.cube` LUT）。
    - **画质与色彩升级（`v44–v52`）**：
      - 基于「徕卡一瞬 M9」同曝光实拍拟合 `baselineEv`（`clamp(-1.15 + log2Isp + 0.75 * log2Adrc, -1.20, 0.40)`），解决室内大白墙过亮与大光比暗部偏黑。
      - `clip_wb_highlights_strip` 彻底修复荧光灯管等高光削顶后的品红/粉边伪色（8 引擎统一受益，正常像素零改动）。
      - `RCD-lite` 边缘导向去马赛克 + ISO 自适应 YCbCr 色度降噪（替代 Malvar 5×5，保持零涂抹锐度）。
      - `64³ (512×512)` 硬件 `GL_TEXTURE_3D` 实时预览 LUT（`32³` 采样网格展开，切换约 `20–50 ms`）+ 四摄 DCP 与实时 CCT（`>300K`）动态刷新。
      - 富士「标准 / 氛围优先 / 白色优先」、4 个经典预设（`CC胶片 / NC复古 / NN日系 / Acros暖`）及最多 8 个自定义配方保存。
      - 支持 `/sdcard/Android/data/com.android.camera/files/anycam/` 外置资产覆盖（含 `profiles.bin`、引擎 `.bin` 与 `arri/LUTs/*.cube`），包内资产保留 100% 离线兜底。
      - 签名锁强校验（`82a1d167...`）+ 冷启动预览 LUT 原子写入/重试加固。
  - 相对 `v43` 基线仅修改 7 个文件，其余底层库与校验字节级一致；已通过 `camera_is_previous()` 支持 `v43` 与旧版 `1.1.0` 无缝覆盖升级。
- **`15U-LeicaMoment-Gallery-r33-Public-OS4050.zip`**（`171,739,714` B）：
  - 相册公开版（`No Cloud`，**不含云端二瞬**），保留全系小米徕卡水印、WestCoast 联名、原画调色、17U 照片与视频滤镜及增益图对齐。

完整哈希与防变砖审计见 [AnyCam v52 发布与校验说明](docs/AnyCam-v52-发布与校验说明.md)（历史说明：[AnyCam v43](docs/AnyCam-v43-发布与校验说明.md)）。

## 故障排查与文档

- 如果更新后 M9 标签消失、调色只在预览有效，或徕卡相框报缺少参数，可按症状核对 APK、保存日志和拍摄参数。 [覆盖更新故障排查](docs/覆盖更新故障排查.md)
- 徕卡分类前 6 款水印提示未识别拍摄参数。 [相册前六款徕卡水印适配](docs/相册前六款徕卡水印适配.md)
- 手动重装相机后，新拍 M9 照片缺少相册标签或入口。 [重装后恢复 M9 标签](docs/M9标签恢复.md)
- 系统已登录小米账号，二瞬仍反复提示登录，或「编辑任务」历史打不开。 [恢复二瞬登录与任务历史](docs/M9登录与任务历史恢复.md)
- 历史版本与维护者参考：[接手指南](docs/接手指南.md) · [版本与实测](docs/版本与实测.md) · [各轮改动记录](docs/各轮改动记录.md) · [排查过程与教训](docs/排查过程与教训.md) · [脱敏验证记录](docs/脱敏验证记录.json)

## 使用与分发

本项目中由维护者创作并有权授权的适用材料采用 **SARNSL-A 1.0**，排除 Anthropic, PBC、其关联方及代表其行事的人员和系统。该自定义源码可见许可不属于 OSI 认可的开源许可。直接衍生版须免费分发。独立付费产品可集成，获取相关功能不得成为另收费、加价或升档的理由。分发及提供修改版网络服务时，按条款提供对应源码并保留署名。 [适用范围与分发说明](USAGE.md) · [许可适用范围](LICENSE-SCOPE.md) · [英文正文](LICENSE) · [中文译文](LICENSE-CHINESE.md)

推荐引用格式如下。

> 本项目引用了 GitHub 上的 [Lawrence-Ding-Hare/Project-Omagari](https://github.com/Lawrence-Ding-Hare/Project-Omagari) 项目。

## 鸣谢

- 感谢 **@Albert_D** 贡献并维护 `1.1.0` 徕卡一瞬相机模块、WebUI 调色与分段 AWB 控制、多摄路由与相册 `r33` 公开版适配（本版双模块均基于其成果整合发布）。
- 感谢 @LOVELYLULU 发起项目、移植适配徕卡一瞬模型，并制作初版补丁包。
- 感谢 @空城泪丶无痕 在 OS4 Beta 期间完成适配、移植原版相机包，并适配高倍率镜头的徕卡一瞬功能。
- 感谢 @苯宝宝是个醚 分享经验及提供可供借鉴的项目。
- 感谢 @NikoRur_QwQRuaa 提供系统文件提取工具。
