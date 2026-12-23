# HiVXE 2.0 开源媒体加速栈

**HiVXE 2.0** 是面向 **海思 Hi3798CV200**、**海思 Hi3798MV310** 与 **国科微 GK6323V100C** 三款 64 位机顶盒芯片的 **Linux 6.18.y** 开源硬件编解码、图像处理与视频后处理方案，配套统一 **FFmpeg 9.1**（同一份 ARM64 二进制三平台通用）。

- **芯片与机型文档**：[Hi3798CV200](https://github.com/HiSilicon-Development/Hi3798Cv200) · [Hi3798MV310](https://github.com/HiSilicon-Development/Hi3798Mv310) · [GK6323V100C](https://github.com/HiSilicon-Development/GK6323V100C)（晨星平台请见 [MSO9385](https://github.com/HiSilicon-Development/MSO9385)）
- **源码与工具链**：[linux-6.18.y](https://github.com/HiSilicon-Development/linux-6.18.y) · [FFmpeg（9.1 分支）](https://github.com/HiSilicon-Development/FFmpeg/tree/9.1) · [manifest](https://github.com/HiSilicon-Development/manifest) · [build](https://github.com/HiSilicon-Development/build)
- **刷机包与 APT 软件源**：[firmware Releases](https://github.com/HiSilicon-Development/firmware/releases/latest) · [repo](https://github.com/HiSilicon-Development/repo)

快速跳转：[架构与内核驱动](#架构与内核驱动) · [三平台能力总表](#三平台能力总表) · [视频与图像解码](#视频与图像解码) · [视频与图像编码](#视频与图像编码) · [后处理、2D 与 HDR 显示](#后处理-2d-与-hdr-显示) · [GK6323V100C 专项说明](#gk6323v100c) · [FFmpeg 9.1 与 Tvheadend 用法](#tvh-profile)

---

<a id="架构与内核驱动"></a>
## 一、架构与内核驱动

### 1. 与原厂 BSP 的核心区别

| 对比维度 | 海思 / 国科原厂 BSP（Linux 3.10 / 4.4） | HiVXE 2.0（主线 Linux 6.18.y） |
| --- | --- | --- |
| **运行架构** | 32 位 AArch32，不同芯片各自维护旧源码树 | 统一 64 位 AArch64 单内核树，覆盖 CV200 / MV310 / GK6323 |
| **用户态接口** | 闭源 `libhi_msp.so` / UNF / MPI / OMX | 纯标准 Linux V4L2 Request / V4L2 M2M + DRM/KMS，零闭源中间件 |
| **内存与零拷贝** | 私有 MMZ 静态预留，空闲不能给系统用 | 标准可复用 CMA + DMA-BUF 零拷贝直通显示与编码 |
| **10-bit 视频路径** | 私有句柄传递 | 三平台均支持 `HT10` 原生瓦片零拷贝直显、`NV15` 紧凑 10-bit 与线性 `P010` |
| **固件依赖** | 需外置多份闭源微码 | 三平台硬解硬件表已全部内置于内核驱动，**无需外部视频固件** |

### 2. 三平台内核驱动对照

所有媒体驱动位于内核树 `drivers/media/platform/hisilicon/`。其中 **GK6323V100C 的视频硬解采用完全独立的 `gk-vdec` 驱动**，与海思 `histb-vdec` 互不干扰：

| 模块 | Hi3798CV200（歌华 DVB-IP100x） | Hi3798MV310（烽火 HG680-KA/KB） | GK6323V100C（移动 CM311-5S-ZG） | 用户态接口 |
| --- | --- | --- | --- | --- |
| **视频解码（VDEC）** | `histb-vdec.ko`（VDH V4R3 + SCD） | `histb-vdec.ko`（VDH V5R6） | `gk-vdec.ko`（VFMW v6.2 + 本地 SMMU） | V4L2 Request + V4L2 M2M |
| **视频编码（VENC）** | `histb-venc.ko`（VEDU V1，H.264） | `histb-venc.ko`（VEDU V500，H.264 / HEVC） | `histb-venc.ko`（VEDU V500，H.264 / HEVC） | V4L2 M2M |
| **视频后处理（VPSS）** | `histb-vpss.ko`（4K/10-bit、四场 DEI/MCDI、TNR、旋转裁剪） | `histb-vpss.ko`（4K/10-bit、两遍硬件 TNR/SNR/DB 与 MCDI 去隔行） | `histb-vpss.ko`（4K/10-bit、两遍硬件 TNR/SNR/DB 与 MCDI 去隔行、裁剪） | 内部管线 + 独立 V4L2 M2M |
| **2D 加速（TDE）** | `histb-tde.ko`（TDE V1，DMA 拷贝与裁剪） | `histb-tde.ko`（TDE V3，DMA 拷贝与裁剪） | `histb-tde.ko`（TDE V3，DMA 拷贝与裁剪） | V4L2 M2M |
| **JPEG 硬解 / 硬编** | `histb-jpgd.ko`（含 1/2–1/8 缩图与直出 RGB）+ `histb-jpge.ko` | `histb-jpgd.ko` | `histb-jpgd.ko` | V4L2 M2M |
| **PNG 硬解** | `histb-png.ko`（1/2/4/8/16-bit） | `histb-png.ko`（8-bit） | `histb-png.ko`（8-bit） | V4L2 M2M |

> **设备节点提示**：`/dev/videoN` 序号会随开机加载顺序变化，脚本或滤镜请通过驱动名自动探测（`hivxescale` 已支持自动发现 VPSS 节点），避免写死固定序号。

---

<a id="三平台能力总表"></a>
## 二、三平台能力总表

符号说明：`✅` 已支持 · `🟨` 部分支持或有边界 · `⏳` 硬件具备但驱动暂未补齐 · `❌` 硬件不支持（不含 CPU 软解）。

| 类别 | 格式 / 功能 | Hi3798CV200 | Hi3798MV310 | GK6323V100C | FFmpeg 9.1 入口 |
| --- | --- | :---: | :---: | :---: | --- |
| **无状态硬解** | H.264 / AVC（8-bit 4:2:0） | ✅ | ✅ | ✅ | `h264_v4l2request` |
| | H.264 逐行双视角 MVC | ✅ | ✅ | ❌ | `h264_v4l2request`（`-mvc 1`） |
| | HEVC / H.265（8-bit & 10-bit Main10） | ✅ | ✅ | ✅ | `hevc_v4l2request` |
| | VP9 Profile 0（8-bit） | ✅ | ❌ | ✅ | `vp9_v4l2request` |
| | VP9 Profile 2（10-bit） | ❌ | ❌ | ✅ | `vp9_v4l2request` |
| | VP8 | ✅ | ❌ | ✅ | `vp8_v4l2request` |
| | MPEG-2（4:2:0，逐行与场隔行） | ✅ | ✅ | ✅ | `mpeg2_v4l2request` |
| | AVS / AVS+ | ✅ | ✅ | ✅ | `cavs_v4l2request` |
| **有状态硬解** | AVS2（8-bit & 10-bit 4K） | ❌ | ✅ | ✅ | `avs2_v4l2m2m` |
| | MPEG-4 Part 2 / VC-1 / WMV3 / MPEG-1 | 🟨 | 🟨 | ⏳ | `mpeg4/vc1/wmv3/mpeg1_v4l2m2m` |
| | VP6 / VP6F | ✅ | ❌ | ⏳ | `vp6_v4l2m2m` / `vp6f_v4l2m2m` |
| | RealVideo 8 / 9 / 10（RV30 / RV40） | ✅ | ❌ | ❌ | `rv30_v4l2m2m` / `rv40_v4l2m2m` |
| **视频硬编** | H.264（1080p，I/P 帧） | ✅ | ✅ | ✅ | `h264_v4l2m2m` |
| | HEVC / H.265 Main（1080p 8-bit，I/P 帧） | ❌ | ✅ | ✅ | `hevc_v4l2m2m` |
| **图像与 2D** | JPEG 硬解（`histb-jpgd`） | ✅（含缩图 + 直出 RGB） | ✅ | ✅ | `mjpeg_v4l2m2m` |
| | JPEG 硬编（`histb-jpge`） | ✅ | ❌ | ❌ | `mjpeg_v4l2m2m` |
| | PNG 硬解（`histb-png`） | ✅（1–16-bit） | ✅（8-bit） | ✅（8-bit） | `png_v4l2m2m` |
| | TDE 2D 拷贝与裁剪（`histb-tde`） | ✅（TDE V1） | ✅（TDE V3） | ✅（TDE V3） | V4L2 M2M |
| **VPSS 后处理** | 线性缩放 / 上变 / 10-bit `NV15`/`P010` | ✅（最高 4K） | ✅（最高 4K） | ✅（最高 4K） | `hivxescale` |
| | 硬件去隔行（DEI + MCDI 运动补偿） | ✅ | ✅ | ✅ | `hivxedei`（支持 `mcdi=1`） |
| | 硬件降噪（TNR / SNR / 去块 DB） | ✅（TNR） | ✅（TNR/SNR/DB） | ✅（TNR/SNR/DB） | V4L2 控件 / `hivxescale` |
| | 硬件镜像与 90/180/270° 旋转 | ✅ | ❌ | ❌ | `hivxescale` |
| **不支持格式** | AV1 / H.266 (VVC) / DivX 3 | ❌ | ❌ | ❌ | 仅软件解码 |

---

<a id="视频与图像解码"></a>
## 三、视频与图像解码要点

- **H.264 / HEVC / MPEG-2 / AVS+**：三平台均走标准无状态 V4L2 Request，支持隔行（MBAFF / 场配对）、10-bit Main10 以及单通 4K→1080p 硬件缩图直出编码器。
- **10-bit 直显路径**：三平台解码 HEVC Main10（及 MV310 / GK6323 解码 AVS2 10-bit）时，均支持 `HT10` 原生瓦片经 DMA-BUF 零拷贝送显 VDP V0 图层，也支持输出线性 `P010` 或紧凑 `NV15`。
- **AVS2（MV310 & GK6323）**：通过有状态 `avs2_v4l2m2m` 支持 8-bit / 10-bit 4K、Open-GOP 与动态显示裁剪协商（CV200 硬件不含 AVS2）。
- **VP8 / VP9（CV200 & GK6323）**：CV200 支持 VP9 8-bit（Profile 0）；GK6323 同时支持 VP9 8-bit 与 10-bit（Profile 2，输出 `P010`）；MV310 硬件不含 VP8/VP9。
- **JPEG 与 PNG 硬解**：
  - `histb-jpgd`：三平台支持 Baseline JPEG（`SOF0`），输出 `NV21` / `NV61` / `GREY`；**CV200 额外支持 1/2、1/4、1/8 硬件缩图和 5 种直出 RGB/ARGB 格式**（不支持 Progressive `SOF2`）。
  - `histb-png`：三平台支持非隔行 8-bit PNG 输出 `RGBA32`，CV200 另支持 1/2/4/16-bit 灰度与截断输出（不支持调色板与 Adam7 隔行）。

---

<a id="视频与图像编码"></a>
## 四、视频与图像编码要点

### 1. 视频编码（`histb-venc`）

| 能力 | Hi3798CV200（VEDU V1） | Hi3798MV310 / GK6323（VEDU V500） |
| --- | :---: | :---: |
| **编码格式** | H.264（最高 1080p） | H.264 & HEVC Main 8-bit（最高 1080p） |
| **帧类型与码控** | I / IDR / P 帧；CBR / VBR / FixQP（GOP 1–300） | 同左 |
| **多平面输入（`NV12M`/`NV21M`）** | ✅（另支持 Packed 4:2:2 `YUYV`/`UYVY`/`YVYU`） | ✅ |
| **色彩与 VUI 信令** | BT.709、BT.2020/HLG、VUI SAR | H.264 / HEVC VUI SAR、BT.2020 / ST.2084 / HLG |
| **多 Slice / ROI** | 按行与按字节多 Slice、周期帧内刷新、8 区 ROI | 支持按行多 Slice（V500 硬件不支持按字节限长、ROI QP-map 与循环行刷新） |
| **B 帧 / 10-bit 编码** | ❌ | ❌ |

### 2. JPEG 编码（`histb-jpge`，仅 CV200）
- 支持 `16..4096 × 16..4096` 的 8-bit Baseline JPEG 编码（支持 `NV12/NV21/YUV420/NV16/NV24/YUYV/YVYU/UYVY` 输入，质量 1–100）。

---

<a id="后处理-2d-与-hdr-显示"></a>
## 五、视频后处理、2D 加速与 HDR 显示

- **VPSS 硬件去隔行与画质滤波（`histb-vpss`）**：
  - 三平台均支持最高 `4096×2304` 线性缩放/上变、10-bit `NV15`/`P010` 以及硬件 **MCDI 运动补偿去隔行**（`hivxedei=mcdi=1`），可将广电 1080i50 / 576i50 零拷贝转换为逐行 50p `NV12` 送入编码器。
  - MV310 / GK6323 通过两遍 VPSS 开放硬件时域降噪（TNR）、空域降噪（SNR）与去块（DB）V4L2 控件；CV200 另支持硬件旋转（90/180/270°）与水平/垂直翻转。
- **TDE 2D 加速（`histb-tde`）**：三平台统一提供标准 V4L2 M2M 硬件 2D 拷贝与裁剪（支持 `BGRA8888` 与 `RGB565`，支持不同输入/输出行跨距与奇数起点裁剪）。
- **VDP 显示与硬件 HDR（`histb-vdp` + `histb-hdmi*`）**：
  - 三平台均支持 HDMI HDR10 / HLG InfoFrame 直通、6 档硬件视频色调映射与交叉转换（`HDR10↔SDR`、`HLG↔SDR`、`HDR10↔HLG`）、图形层混合（CV200 GDM / MV310 & GK6323 GHDR），以及硬件锐化、动态对比度（DCI/ACC）、色彩管理（ACM）画质调节。
  - CV200 额外支持 V1 水平缩放、WBC 回写（NV12/NV21）与 TV-Led DV 隧道；MV310（Q6）与 GK6323（Q9）分别按硅片特性匹配对应 V0 动态缩放系数。

---

<a id="gk6323v100c"></a>
## 六、GK6323V100C 专项说明

GK6323V100C 的板级规格与刷机见 [GK6323V100C 仓库](https://github.com/HiSilicon-Development/GK6323V100C)。媒体能力小结如下：

- **完整支持**：`gk-vdec`（H.264 / HEVC 8&10-bit / VP9 8&10-bit / AVS2 8&10-bit / MPEG-2 / VP8 / AVS+，硬件表内置）、`histb-venc`（H.264 + HEVC V500，含按行多 Slice 与 VUI SAR/HDR）、`histb-vpss`（4K/10-bit、硬件 TNR/SNR/DB 与 MCDI 去隔行）、`histb-jpgd` / `histb-png` / `histb-tde`，以及 4K60 10-bit HDMI + `HIHDR_V` / `GHDR` / VDP PQ。
- **暂未补齐**：`MPEG-4 / VC-1 / VP6 / MPEG-1` 已有驱动后端，待按需补全测试；硬件 90/270° 旋转未开放。
- **硬件不支持**：RealVideo（RV30/RV40）、AV1、H.266、JPEG 硬编、H.264 MVC。

---

<a id="tvh-profile"></a>
## 七、配套 FFmpeg 9.1 与 Tvheadend 转码配置

### 1. 常用 FFmpeg 9.1 组件

| 类别 | 组件名 | 适用平台 |
| --- | --- | --- |
| **V4L2 Request 硬解** | `h264_v4l2request`、`hevc_v4l2request`、`mpeg2_v4l2request`、`cavs_v4l2request` | 三平台 |
| | `vp8_v4l2request`、`vp9_v4l2request` | CV200（VP9 8-bit）、GK6323（VP9 8/10-bit） |
| **V4L2 M2M 硬解** | `avs2_v4l2m2m` | MV310、GK6323 |
| | `mpeg4_v4l2m2m`、`vc1_v4l2m2m`、`wmv3_v4l2m2m`、`mpeg1_v4l2m2m` | CV200、MV310 |
| | `vp6_v4l2m2m`、`vp6f_v4l2m2m`、`rv30_v4l2m2m`、`rv40_v4l2m2m` | CV200 |
| | `mjpeg_v4l2m2m`、`png_v4l2m2m` | 三平台 |
| **V4L2 M2M 硬编** | `h264_v4l2m2m` | 三平台 |
| | `hevc_v4l2m2m` | MV310、GK6323 |
| | `mjpeg_v4l2m2m` | CV200 |
| **硬件滤镜** | `hivxescale`（自动发现 VPSS，支持 4K/10-bit/裁剪/旋转翻转）、`hivxedei`（支持 `mcdi=1`） | 三平台 |

> 调用有状态解码器（如 `avs2_v4l2m2m`）时，将 `-c:v avs2_v4l2m2m` 放在 `-i` 前，**不要**同时传 `-hwaccel v4l2request`。

### 2. 常用命令与环境变量

```bash
# 无状态硬解（CV200 / MV310 / GK6323）
ffmpeg -hwaccel v4l2request -hwaccel_output_format nv12 -i input.ts -f null -

# AVS2 硬解（MV310 / GK6323，自动协商 8-bit nv12 或 10-bit p010le）
ffmpeg -c:v avs2_v4l2m2m -i input.avs2 -f null -

# 硬件去隔行 + H.264 / HEVC 硬编转码（三平台均支持 mcdi=1）
ffmpeg -hwaccel v4l2request -hwaccel_output_format drm_prime -i input_1080i.ts \
  -vf hivxedei=mcdi=1 -c:v h264_v4l2m2m -num_capture_buffers 16 -b:v 6000000 -g 50 \
  -c:a copy output.ts

# 独立 VPSS 硬件缩放与降噪
-vf 'hivxescale=w=1280:h=720:tnr=1'
```

常用控制环境变量：
- `HISTB_V4L2REQUEST_MAIN10_NV12=1`：强制 HEVC Main10 输出 8-bit `NV12` 以直通 8-bit 编码器。
- `HISTB_V4L2REQUEST_CAPTURE_SIZE=1920x1080`：解码端单通硬件缩放至目标尺寸。
- `HISTB_V4L2M2M_CAPTURE_SIZE=1920x1080` + `HISTB_V4L2M2M_NV12=1`：AVS2 解码端单通 4K→1080p `NV12` 输出。

### 3. Tvheadend Stream Profile 配置

1. 在 Tvheadend Web 界面打开 **Configuration → Stream → Stream Profiles → Add → MPEG-TS Spawn**。
2. 填写：Name 填 `hivxe`，勾选 **Enabled**，Command line 填 `/usr/local/bin/hivxe-transcode`（不附加参数），Mime type 填 `video/mp2t`。
3. 在 **Access Entries** 中为播放账号放行 `hivxe` Profile，并确认运行 Tvheadend 的用户已加入 `video` 和 `render` 用户组，重启服务即可通过 `?profile=hivxe` 调用。

---

## 八、参考资料

- [HiSilicon Hi3798C V200 Brief Data Sheet](https://www.silicondevice.com/file.upload/images/Gid1562Pdf_Hi3798CV200.pdf)
- [HiSTBLinux R005 SPC050](https://github.com/JasonFreeLab/HiSTBLinuxV100R005C00SPC050) / [SPC060](https://github.com/JasonFreeLab/HiSTBLinuxV100R005C00SPC060)
- [HiSilicon-Development FFmpeg（9.1 分支）](https://github.com/HiSilicon-Development/FFmpeg/tree/9.1) · [官方 FFmpeg](https://ffmpeg.org/download.html#releases)
