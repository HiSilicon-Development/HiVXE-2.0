# HiVXE 2.0 开源媒体加速栈：Hi3798CV200、Hi3798MV310 与 GK6323V100C

HiVXE 2.0 是面向 **海思 Hi3798CV200**、**海思 Hi3798MV310** 与 **国科微 GK6323V100C** 三款机顶盒 SoC 的 **Linux 6.18.y** 开源硬件编解码、图像处理与视频后处理方案，配套统一 **HiVXE FFmpeg 9.1**（同一份二进制兼容三平台）。

快速跳转：[架构与内核驱动](#架构与内核驱动) · [三平台能力总览](#三平台能力总览) · [视频与图像解码](#视频与图像解码) · [视频与图像编码](#视频与图像编码) · [视频后处理](#视频后处理) · [GK6323V100C 专项说明](#gk6323v100c) · [FFmpeg 与 Tvheadend 配置](#tvh-profile) · [参考资料](#参考资料)

---

<a id="架构与内核驱动"></a>
## 一、架构与内核驱动

### 1. 三平台内核驱动对照

三颗芯片共用同一套 Linux 6.18.y 内核源码树（`drivers/media/platform/hisilicon/`），通过设备树 `compatible` 在运行时分发对应硬件后端。其中 **GK6323V100C 的视频解码器采用完全独立的 `gk-vdec` 驱动**，与海思 `histb-vdec` 物理隔离，互不影响：

| 媒体模块 | Hi3798CV200（歌华 DVB-IP100x） | Hi3798MV310（华为 EC6110-T） | GK6323V100C（移动 CM311-5S-ZG） | 用户态接口 |
| --- | --- | --- | --- | --- |
| **视频解码（VDEC）** | `histb-vdec.ko`<br>VDH V4R3 + SCD AVSP DSP | `histb-vdec.ko`<br>VDH V5R6 | `gk-vdec.ko`（独立驱动）<br>VFMW v6.2 / V5R7B5 + 本地 SMMU | 无状态 V4L2 Request + 有状态 V4L2 M2M |
| **视频编码（VENC）** | `histb-venc.ko`<br>VEDU V1（仅 H.264） | `histb-venc.ko`<br>VEDU V500（H.264 + HEVC） | `histb-venc.ko`<br>VEDU V500（H.264 + HEVC） | V4L2 M2M 编码器 |
| **视频后处理（VPSS）** | `histb-vpss.ko`<br>ZME / 四场硬件 DEI / MCDI / TNR / 旋转裁剪 | `histb-vpss.ko`<br>V5R6 tile→linear / 4K 缩放上变 / 硬件 DEI (`hivxedei`) / 10-bit `NV15`/`P010` | `histb-vpss.ko`<br>4K 缩放上变 / 硬件 DEI (`hivxedei`) / 10-bit `NV15`/`P010` / 偶数对齐裁剪 | 内部管线 + 独立 V4L2 M2M（三平台均含 DEI ioctl） |
| **JPEG 解码（JPGD）** | `histb-jpgd.ko`（Baseline + 受限 SOF1） | `histb-jpgd.ko`（Baseline） | `histb-jpgd.ko`（Baseline） | 独立 V4L2 M2M 解码器 |
| **JPEG 编码（JPGE）** | `histb-jpge.ko`（Baseline） | 未启用 | 未启用 | 独立 V4L2 M2M 编码器 |
| **PNG 解码（PNG）** | `histb-png.ko`（含 1/2/4/8/16-bit） | `histb-png.ko`（8-bit） | `histb-png.ko`（8-bit） | 独立 V4L2 M2M 解码器 |
| **媒体 SMMU** | `histb-media-smmu.ko`（低 1G 恒等 + 高 1G IOVA） | 物理 DMA32 直通 | `gk-vdec` 内置独立本地 SMMU | 内核内部组件 |

> **节点识别提示**：`/dev/videoN` 与 `/dev/mediaN` 编号随模块探测顺序动态分配，请通过驱动名（`histb-vdec`、`gk-vdec`、`histb-venc`、`histb-vpss`、`histb-jpgd`、`histb-jpge`、`histb-png`）或 `media-ctl -p` 定位节点，避免硬编码序号。

### 2. 运行时固件要求

- **Hi3798CV200 / Hi3798MV310**：在 **Linux 6.18.y** 中，H.264 / HEVC CABAC 与 AVS/AVS+ 硬解所需硬件表已直接内置于内核驱动（`histb-vdec-tables.c`），**不再需要外部 `/lib/firmware/hisilicon/histb-*.bin` 固件文件**。
  - 从旧版 Linux 6.12.y 升级并确认已重启进入 6.18.y 新内核后，可通过更新包自带的 `sudo ./update.sh --cleanup-obsolete` 安全清理旧版残留的 `hisilicon/histb-h264-cabac.bin`、`hisilicon/histb-hevc-cabac.bin`、`hisilicon/histb-avsp.bin`。
- **GK6323V100C**：`gk-vdec` 所需硬件表同样内置于驱动中，**无需额外外部固件文件**。

### 3. 与海思原厂 BSP（SPC060）的核心架构差异

| 维度 | 原厂 BSP（Linux 3.10 / 4.4） | 本项目 Linux 6.18.y（HiVXE 2.0） |
| --- | --- | --- |
| **系统架构** | 32 位 AArch32，多 SoC 源码树割裂 | 统一 64 位 AArch64 单内核树，跨 CV200 / MV310 / GK6323 |
| **用户态接口** | 私有 MSP/UNF/MPI/OMX 闭源库（`libhi_msp.so`） | 零闭源中间件，纯标准 V4L2 Request / M2M + DRM/KMS |
| **内存管理** | 私有 MMZ 静态切分预留内存 | 标准 Linux CMA（空闲可复用）+ DMA-BUF 零拷贝共享 |
| **10-bit 传递** | 私有 VPSS/VO 句柄传递 | 三平台均支持 `HT10` (`YUV420_10BIT`) 原生 tile 零拷贝直显、线性 `P010` 与紧凑 `NV15` 输出 |
| **硬件后处理** | 与 VDEC/VO 深度耦合，无独立接口 | 独立 `histb-vpss` 驱动，三平台均开放 4K 缩放/上变与硬件 DEI (`hivxedei`)，CV200 另支持 MCDI / TNR |

---

<a id="三平台能力总览"></a>
## 二、三平台能力总览

符号说明：`✅` 已实现并开放 · `🟨` 部分支持或存在已知边界 · `⏳` 硬件具备能力但驱动暂未实现 · `❌` 硬件不支持或未开放（纯 CPU 软解不计入）。

| 类别 | 格式 / 功能 | Hi3798CV200 | Hi3798MV310 | GK6323V100C | 接口 / FFmpeg 入口 |
| --- | --- | :---: | :---: | :---: | --- |
| **视频解码（无状态）** | H.264 / AVC（8-bit 4:2:0） | ✅ | ✅ | ✅ | `h264_v4l2request` |
| | H.264 逐行双视角 MVC | ✅ | ✅ | ❌ | `h264_v4l2request`（`-mvc 1`） |
| | HEVC / H.265 Main（8-bit） | ✅ | ✅ | ✅ | `hevc_v4l2request` |
| | HEVC / H.265 Main 10（10-bit） | ✅ | ✅ | ✅ | `hevc_v4l2request`（HT10/NV15/P010/NV12） |
| | VP9 Profile 0（8-bit） | ✅ | ❌ | ✅ | `vp9_v4l2request` |
| | VP9 Profile 2（10-bit） | ❌ | ❌ | ✅ | `vp9_v4l2request`（P010） |
| | VP8（Version 0–3） | ✅ | ❌ | ✅ | `vp8_v4l2request` |
| | MPEG-2（Simple / Main / High 4:2:0） | ✅ | ✅ | ✅ | `mpeg2_v4l2request` |
| | AVS / AVS+ | ✅ | ✅ | ✅ | `cavs_v4l2request` |
| **视频解码（有状态）** | AVS2（Main 8-bit / Main10 10-bit） | ❌ | ✅ | ✅ | `avs2_v4l2m2m` |
| | MPEG-4 Part 2（SP / ASP 子集） | 🟨 | 🟨 | ⏳ | `mpeg4_v4l2m2m` |
| | VC-1 / WMV3 | 🟨 | 🟨 | ⏳ | `vc1_v4l2m2m` / `wmv3_v4l2m2m` |
| | VP6 / VP6F（逐行） | ✅ | ❌ | ⏳ | `vp6_v4l2m2m` / `vp6f_v4l2m2m` |
| | MPEG-1（Stateful M2M） | 🟨 | 🟨 | ⏳ | `mpeg1_v4l2m2m` |
| | RealVideo 8 / 9 / 10（RV30 / RV40） | ✅ | ❌ | ❌ | `rv30_v4l2m2m` / `rv40_v4l2m2m` |
| **视频编码** | H.264（Baseline / Main / High，I/P 帧） | ✅ | ✅ | ✅ | `h264_v4l2m2m` |
| | HEVC / H.265 Main（8-bit，I/P 帧） | ❌ | ✅ | ✅ | `hevc_v4l2m2m` |
| **图像编解码** | JPEG 硬解（`histb-jpgd`） | ✅（SOF0+SOF1） | ✅（SOF0） | ✅（SOF0） | `mjpeg_v4l2m2m` |
| | JPEG 硬编（`histb-jpge`） | ✅ | ❌ | ❌ | `mjpeg_v4l2m2m` |
| | PNG 硬解（`histb-png`） | ✅（1/2/4/8/16-bit） | ✅（8-bit） | ✅（8-bit） | `png_v4l2m2m` |
| **视频后处理** | 独立 VPSS 线性缩放 / 裁剪 / 上变 | ✅（最高 4096×2304） | ✅（最高 4096×2304 + 10-bit） | ✅（最高 4096×2304 + 10-bit） | `hivxescale` / V4L2 M2M |
| | 硬件去隔行（DEI） | ✅（含 MCDI） | ✅（`hivxedei=mcdi=0`） | ✅（`hivxedei=mcdi=0`） | `hivxedei` |
| | 逐行降噪（TNR）、旋转、翻转 | ✅ | ❌ | ❌ | V4L2 控件 / `hivxescale` |
| **不支持格式** | AV1 / H.266 (VVC) / DivX 3 / 独立 H.263 | ❌ | ❌ | ❌ | 仅支持软件解码 |

---

<a id="视频与图像解码"></a>
## 三、视频与图像解码

### 1. H.264 / AVC 与双视角 MVC
- **三平台通用能力**：通过 `V4L2_PIX_FMT_H264_SLICE`（无状态 Request）支持 Baseline / Main / High（8-bit 4:2:0，最高几何 `4096×2304`）、I/P/B 帧、CAVLC/CABAC、多 Slice、加权预测、Scaling Lists、MBAFF 及上下场配对，输出线性 `NV12` / `NV21`。
- **平台差异**：
  - **CV200 & MV310**：支持逐行双视角 MVC（Stereo High / Multiview High，命令行加 `-mvc 1 -threads 1 -hwaccel v4l2request`）；CV200 另支持逐行 Extended CAVLC 子集与 High Monochrome（8-bit 灰度）。
  - **GK6323V100C**：支持标准 8-bit 4:2:0 AVC（含多 Slice 与 MBAFF 隔行）；暂未实现双视角 MVC。
- **不支持**：High 10 / 4:2:2 / 4:4:4、SVC、FMO、ASO、数据分割及 SP/SI slice。

### 2. HEVC / H.265
- **三平台通用能力**：通过 `V4L2_PIX_FMT_HEVC_SLICE` 支持 Main（8-bit）与 Main 10（10-bit 4:2:0），涵盖 I/P/B slice、Tiles、WPP、PCM、SAO、去块滤波、Scaling Lists、加权预测与长期参考；CV200 另兼容 Main Still Picture 与仅使用基础工具的 Main Intra / Main 10 Intra。
- **10-bit 输出路径差异**：
  - **Hi3798CV200**：支持 **HT10**（VDH 原生 10-bit tile 经 DMA-BUF 直通 VDP V0 图层零拷贝显示）、**NV15**（VPSS 硬件写出紧凑 10-bit）、**P010**（CPU 展开到 16-bit 容器）以及 **NV12**（VPSS 硬件单通 4K→1080p 降 8-bit 供编码使用）。
  - **Hi3798MV310**：支持 **HT10** (`YUV420_10BIT`) 零拷贝直显、`NV15` / `P010` 10-bit 及单通 4K→1080p `NV12` 输出。
  - **GK6323V100C**：支持 **HT10** (`YUV420_10BIT`) 零拷贝直显 V0、`NV15` / `P010`（10-bit Main10）及 `NV12` / `NV21` 单通 4K→1080p 硬件缩放输出。
- **不支持**：RExt（4:2:2 / 4:4:4 / 12-bit）、SCC 与 Dolby Vision 双层合成。

### 3. AVS / AVS+ 与 AVS2
- **AVS / AVS+（三平台支持）**：通过 `V4L2_PIX_FMT_AVS_SLICE` 支持基准档次（`0x20`）与广电档次（`0x48`），涵盖 I/P/B 帧、逐行与合并场图像、AEC 与 PAWQ。三平台所需解码表均已内置于内核驱动，无需外部固件。
- **AVS2（MV310 与 GK6323V100C 支持，CV200 不支持）**：通过有状态 `V4L2_PIX_FMT_AVS2`（配套 FFmpeg 9.1 `avs2_v4l2m2m`）支持 Main 8-bit 与 Main10 10-bit（4:2:0，最高 4K），涵盖 I/P/B/F/S/G/GB 帧、Open-GOP、LCU 16/32/64、ALF/SAO/WQ 及 `SOURCE_CHANGE` / `V4L2_SEL_TGT_COMPOSE` 显示裁剪协商。

### 4. VP8、VP9 与 VP6
- **VP8（CV200 与 GK6323 支持，MV310 不支持）**：通过 `V4L2_PIX_FMT_VP8_FRAME` 支持 Version 0–3、1/2/4/8 Token Partitions、Segmentation 与 AltRef。
- **VP9（CV200 与 GK6323 支持，MV310 不支持）**：通过 `V4L2_PIX_FMT_VP9_FRAME` 支持帧上下文更新、Loop Filter、Tiles、Segmentation 与 Show-existing。
  - **CV200**：仅开放 **Profile 0（8-bit）**；V4R3 硬件无可用的 10-bit 低位存储路径，不支持 Profile 2。
  - **GK6323V100C**：同时支持 **Profile 0（8-bit NV12/NV21）与 Profile 2（10-bit P010）**，支持硬件压缩头解析。
- **VP6 / VP6F（CV200 支持，GK6323 待补齐，MV310 不支持）**：CV200 通过有状态 `vp6_v4l2m2m` / `vp6f_v4l2m2m` 支持逐行算术与独立分区 Huffman（不支持 VP6A Alpha 与隔行）。

### 5. MPEG-2、MPEG-1、MPEG-4 Part 2、VC-1 与 RealVideo
- **MPEG-2（三平台支持）**：通过 `V4L2_PIX_FMT_MPEG2_SLICE` 支持 Simple / Main / High 4:2:0 子集、逐行帧与独立上下场配对（不支持 4:2:2 与可分级扩展）。
- **MPEG-1（CV200 / MV310 部分支持，GK6323 待补齐）**：
  - CV200 支持半像素运动，HiVXE FFmpeg 9.1 对 `f_code=1..6` 的整像素运动自动转为等价半像素语法；`f_code=7` 整像素需回退软解。
  - MV310 支持半像素运动，但奇数整像素运动矢量存在色度偏差。
- **MPEG-4 Part 2（CV200 / MV310 部分支持，GK6323 待补齐）**：有状态 `mpeg4_v4l2m2m` 支持 SP/ASP 常见工具（I/P/B-VOP、QPEL、1–3 点 GMC、Packed bitstream、隔行、跳过 N-VOP）；不支持 short video header、静态 sprite、OBMC 与数据分割。
- **VC-1 / WMV3（CV200 / MV310 部分支持，GK6323 待补齐）**：有状态 `vc1_v4l2m2m` / `wmv3_v4l2m2m` 支持 Simple / Main（Annex L）与 Advanced（Annex G）、逐行与帧/场隔行；Advanced SKIP 帧与 Range Mapping 包含内核 CPU 辅助步骤。
- **RealVideo 8/9/10（仅 CV200 支持）**：`rv30_v4l2m2m` 与 `rv40_v4l2m2m` 有状态解码，输出线性 `NV12`（不支持跨分辨率 RPR）。MV310 与 GK6323 硬件均无 RealVideo 解码能力。

### 6. 独立图像硬解：JPEG 与 PNG
- **JPEG（`histb-jpgd`，三平台支持）**：对应 `mjpeg_v4l2m2m`，支持 8-bit Baseline Sequential（`SOF0`，采样 4:0:0 / 4:2:0 / 4:2:2 / 4:4:4），输出 `NV21` / `NV61` / `GREY`；CV200 额外支持受限 8-bit 扩展顺序（`SOF1`）。三平台均不支持 Progressive（`SOF2`）、无损、算术编码与 12-bit。
- **PNG（`histb-png`，三平台支持）**：对应 `png_v4l2m2m`，支持非隔行 8-bit 灰度/RGB/Gray+Alpha/RGBA 与 `tRNS`，输出 `RGBA32`；CV200 额外支持非隔行 1/2/4-bit 灰度与 16-bit 通道截断输出。三平台均不支持调色板（Indexed）、Adam7 隔行与 APNG。

---

<a id="视频与图像编码"></a>
## 四、视频与图像编码

### 1. 视频编码（`histb-venc`）

| 特性 | Hi3798CV200（VEDU V1） | Hi3798MV310（VEDU V500） | GK6323V100C（VEDU V500） |
| --- | :---: | :---: | :---: |
| **H.264（Baseline / Main / High）** | ✅（关闭 8×8 变换） | ✅（开启 8×8 变换） | ✅（开启 8×8 变换） |
| **HEVC / H.265 Main（8-bit）** | ❌ | ✅ | ✅ |
| **帧类型与码控** | I / IDR / P 帧；CBR / VBR / FixQP（GOP 1–300） | 同左 | 同左 |
| **分数帧率与 VUI SAR** | ✅ | ✅ | ✅ |
| **多平面输入（`NV12M` / `NV21M`）** | ✅ | ✅ | ✅ |
| **Packed 4:2:2（`YUYV`/`UYVY`/`YVYU`）** | ✅ | ❌ | ❌ |
| **H.264 / HEVC 色彩协商及 VUI 信令** | ✅（BT.709、BT.2020/HLG、全幅或限幅） | ✅（H.264/HEVC VUI，含 BT.2020/ST.2084/HLG） | ✅（H.264/HEVC VUI，含 BT.2020/ST.2084/HLG） |
| **多 Slice / 周期强制 IDR / ROI（最多 8 区）** | ✅ | ❌ | ❌ |
| **B 帧 / 10-bit 编码 / 压入式 OSD 水印** | ❌ | ❌ | ❌ |

- 编码分辨率上限为 `1920×1088`（1080p 级，支持左上角 4 像素对齐裁剪）；实际实时帧率受芯片档位与码流复杂度限制（CV200 / GK6323 标称 1080p30）。
- 配套 FFmpeg 9.1 编码器入口：`h264_v4l2m2m`（三平台）与 `hevc_v4l2m2m`（MV310 & GK6323）。

### 2. JPEG 图像编码（`histb-jpge`，仅 CV200）
- 支持 8-bit Baseline Sequential（`SOF0` / JFIF，`16..4096 × 16..4096`，宽 16 / 高 8 对齐），支持 `NV12` / `NV21` / `YUV420` / `NV16` / `NV24` / `YUYV` / `YVYU` / `UYVY` 输入及质量控制（1–100）。
- 不支持硬件旋转（需要旋转时请使用 CV200 独立 VPSS 旋转控件）。

---

<a id="视频后处理"></a>
## 五、视频后处理（`histb-vpss`）

| 后处理能力 | Hi3798CV200 | Hi3798MV310 | GK6323V100C | 说明 |
| --- | :---: | :---: | :---: | --- |
| **VDEC 内部 tile→linear 与 ZME 缩小** | ✅ | ✅ | — | CV200 / MV310 依赖 VPSS 转换解码 tile 输出；GK6323 `gk-vdec` 直接输出线性帧 |
| **独立 VPSS M2M 缩放、上变与格式转换** | ✅（最高 4096×2304、4:2:2 输入） | ✅（最高 4096×2304、`NV12/NV21/NV15/P010`） | ✅（最高 4096×2304、`NV12/NV21/NV15/P010` 与偶数裁剪） | 对应 `hivxescale`（自动探测 VPSS 节点）或标准 V4L2 M2M |
| **硬件去隔行（`hivxedei`）与 MCDI** | ✅（四场 DEI + MCDI） | ✅（硬件 DEI，`hivxedei=mcdi=0` 实测 46–47 fps） | ✅（硬件 DEI，`hivxedei=mcdi=0` 实测 48–49 fps） | 将 1080i50/576i50 转为逐行线性 `NV12` DMA-BUF 零拷贝直通编码器 |
| **线性逐行降噪（TNR）** | ✅ | ❌ | ❌ | CV200 专属（HD `NV12/NV21`，`hivxescale=...:tnr=1`） |
| **镜像、旋转（90/180/270°）与裁剪** | ✅ | ❌ | 🟨（仅偶数对齐裁剪） | CV200 独立 VPSS `HFLIP`/`VFLIP`/`ROTATE`/`CROP` |
| **HDR10 → SDR 色调映射** | ❌ | ❌ | ❌ | 10-bit→8-bit 仅做位深转换，不做 HDR 色调映射 |
| **软件倍频去隔行（`hivxebob`）** | ✅（CPU） | ✅（CPU） | ✅（CPU） | FFmpeg 内置纯软件 bob 滤镜，供无硬件 DEI 平台使用 |

> **硬件安全防护**：`histb-vpss` 在驱动层统一配置了独占 STT 统计写回缓冲、非安全 AXI 访问属性（`prot = 2`）以及超时总线复位隔离，避免在开启 TEE 防火墙的设备上出现总线挂死。

---

<a id="gk6323v100c"></a>
## 六、GK6323V100C 专项状态汇总

[GK6323V100C 硬件与设备说明](https://github.com/HiSilicon-Development/GK6323V100C) 介绍了 SoC 规格与 CM311-5S-ZG 板级适配。在媒体加速侧，GK6323V100C 的实现状态如下：

### 1. 已支持并验证
- **独立视频硬解（`gk-vdec.ko`，同一 `/dev/video` 节点动态支持无状态 Request 与有状态 M2M，无需外部固件）**：
  - 无状态（`v4l2request`）：**H.264**（含多 Slice / MBAFF）、**HEVC**（Main 8-bit + Main10 10-bit P010）、**VP9**（Profile 0 8-bit + Profile 2 10-bit P010）、**MPEG-2**（逐行/隔行/场配对）、**VP8**、**AVS / AVS+**。
  - 有状态（`v4l2m2m`）：**AVS2**（Main 8-bit NV12/NV21 + Main10 10-bit P010、Open-GOP、最高 4K、支持 `COMPOSE` 显示裁剪，配套 FFmpeg `avs2_v4l2m2m`）。
- **视频硬编（`histb-venc.ko`）**：**H.264**（Baseline / Main / High）与 **HEVC Main**（`NV12M`/`NV21M`）。
- **图像硬解（`histb-jpgd.ko`、`histb-png.ko`）**：Baseline **JPEG**（`GREY`/`NV21`/`NV61`）与 8-bit **PNG**（`RGBA32`）。
- **后处理与显示直通（`histb-vpss.ko`、`histb-vdp.ko`、`histb-hdmi-mv310.ko`）**：
  - 支持最高 `4096×2304` 线性缩放/上变、10-bit `NV15`/`P010` 硬件 CTS10、`hivxedei=mcdi=0` 硬件去隔行（1080i50 实测 48–49 fps 零拉丝）及 4K HEVC10/AVS2 单通 1080p 硬缩放。
  - 支持 **4K60 YUV420 / 4K30 RGB / 10-bit HDMI**、4 物理图层（`G0+G1+V0+V1`）、**`HT10` (`YUV420_10BIT`) 零拷贝直显 V0**、全套 `HIHDR_V`（6 档 HDR↔SDR 色调映射）与 `GHDR`（SDR OSD→HDR 防刺眼）。

### 2. 暂未实现（硬件具备能力，后续可按需补齐）
- **高级 VPSS 特性**：TNR、MCDI 运动补偿与硬件 90/270° 旋转尚未开放；`MPEG-4 / VC-1 / VP6 / MPEG-1` 已有驱动后端，可按需补齐全量边界测试。

### 3. 硬件不支持
- **RealVideo（RV30 / RV40）**：GK6323 原厂 VFMW 无 RealVideo 硬件 HAL。
- **AV1 / H.266 (VVC)**：硬件不支持。
- **JPEG 硬编（JPGE）**：未启用。
- **H.264 逐行双视角 MVC**：未在 `gk-vdec` 中实现。

---

<a id="tvh-profile"></a>
## 七、配套 FFmpeg 9.1 与 Tvheadend 转码配置

### 1. 统一 HiVXE FFmpeg 9.1 组件清单

本项目基于官方 FFmpeg 9.1 维护统一的硬件加速分支，同一份 ARM64 构建可同时运行于 **Hi3798CV200 / Hi3798MV310 / GK6323V100C**（源码构建见 [manifest](https://github.com/HiSilicon-Development/manifest)，DVBIP-1001/1002/1004/1006 可通过官方 APT 仓库 [repo](https://github.com/HiSilicon-Development/repo) 安装 `dvbip-hivxe-ffmpeg`）：

| 类别 | 组件名 | 适用平台 |
| --- | --- | --- |
| **V4L2 Request 硬解** | `h264_v4l2request`、`hevc_v4l2request`、`mpeg2_v4l2request`、`cavs_v4l2request` | 三平台通用 |
| | `vp8_v4l2request`、`vp9_v4l2request` | CV200（VP9 8-bit）、GK6323（VP9 8/10-bit） |
| **V4L2 M2M 硬解** | `avs2_v4l2m2m`（支持 8-bit `nv12`/`nv21` 与 10-bit `p010le`） | MV310、GK6323 |
| | `mpeg4_v4l2m2m`、`vc1_v4l2m2m`、`wmv3_v4l2m2m`、`mpeg1_v4l2m2m` | CV200、MV310 |
| | `vp6_v4l2m2m`、`vp6f_v4l2m2m`、`rv30_v4l2m2m`、`rv40_v4l2m2m` | CV200 |
| | `mjpeg_v4l2m2m`、`png_v4l2m2m` | 三平台通用 |
| **V4L2 M2M 硬编** | `h264_v4l2m2m` | 三平台通用 |
| | `hevc_v4l2m2m` | MV310、GK6323 |
| | `mjpeg_v4l2m2m` | CV200 |
| **视频滤镜** | `hivxedei`、`hivxescale` | 三平台通用（硬件加速；MV310/GK6323 使用 `hivxedei=mcdi=0`） |
| | `hivxebob`、`format`、`scale`、`fps`、`null` | 三平台通用（软件） |

> 使用有状态 M2M 解码器（如 `avs2_v4l2m2m`）时，将 `-c:v avs2_v4l2m2m` 放在 `-i` 之前，**不要**同时叠加 `-hwaccel v4l2request`。

### 2. Tvheadend Stream Profile 配置

1. 进入 Tvheadend Web 界面：**Configuration → Stream → Stream Profiles** → 点击 **Add**，选择 **MPEG-TS Spawn**。
2. 填写配置：
   - **Name**：`hivxe`
   - **Enabled**：勾选
   - **Command line**：`/usr/local/bin/hivxe-transcode`（只填绝对路径，不附加参数）
   - **Mime type**：`video/mp2t`
3. 权限检查：
   - 在 **Access Entries** 中允许播放账号使用 `hivxe` Profile。
   - 确保运行 Tvheadend 的用户（如 `hts`）已加入 `video` 与 `render` 组，修改后重启 `tvheadend`。
   - 播放时显式选择 `hivxe`（例如 URL 附带 `?profile=hivxe`）。

> **多平台脚本提示**：默认 `hivxe-transcode` 面向 CV200 广播流（V4L2 Request 硬解 → 超 1080p 等比缩小 → `hivxedei` 四场硬件去隔行 → `h264_v4l2m2m` 8 Mbps 硬编 → 音频字幕 copy）。在 **MV310 / GK6323** 上使用时，请复制脚本为独立副本，移除 `-vf hivxedei`（隔行源按需改用软去隔行），并可按需切换 `-c:v hevc_v4l2m2m`。

### 3. 常用环境变量与命令参考

- **Request / M2M 常用环境变量**：
  - `HISTB_V4L2REQUEST_DEFER_CAPTURE_WAIT=auto`：延迟等待解码完成以实现解编并行流水（彻底关闭需 `unset`）。
  - `HISTB_V4L2REQUEST_MAIN10_NV12=1`：强制 HEVC Main10 输出 8-bit `NV12` 以对接 8-bit 编码/滤镜（需保留 10-bit 时 `unset`）。
  - `HISTB_V4L2REQUEST_CAPTURE_SIZE=1920x1080` / `HISTB_V4L2REQUEST_MAX_CAPTURE_SIZE=1920x1080`：解码端单通硬件缩放至目标尺寸。
  - `HISTB_V4L2M2M_CAPTURE_SIZE=1920x1080` + `HISTB_V4L2M2M_NV12=1`：有状态 `avs2_v4l2m2m` 单通 4K→1080p `NV12` 硬件缩放直通编码器。
- **典型命令示例**：
  - **CV200 / MV310 / GK6323 无状态硬解到软件帧**：
    ```bash
    ffmpeg -hwaccel v4l2request -hwaccel_output_format nv12 -i input.ts -f null -
    ```
  - **GK6323 / MV310 AVS2 有状态硬解（自动协商 8-bit NV12 或 10-bit P010LE）**：
    ```bash
    ffmpeg -c:v avs2_v4l2m2m -i input.avs2 -f null -
    ```
  - **H.264 / HEVC 硬件编码参数**：
    ```bash
    # H.264（三平台）
    -c:v h264_v4l2m2m -num_capture_buffers 16 -b:v 8000000 -g 50
    # HEVC（MV310 / GK6323）
    -c:v hevc_v4l2m2m -num_capture_buffers 16 -b:v 5000000 -g 50
    ```
  - **CV200 独立 VPSS 缩放与降噪**：
    ```bash
    -vf 'hivxescale=device=/dev/videoN:w=1280:h=720:tnr=1'
    ```

---

<a id="参考资料"></a>
## 八、参考资料

- [HiSilicon Hi3798C V200 Brief Data Sheet](https://www.silicondevice.com/file.upload/images/Gid1562Pdf_Hi3798CV200.pdf)
- [HiSTBLinux R005 SPC050](https://github.com/JasonFreeLab/HiSTBLinuxV100R005C00SPC050) / [SPC060](https://github.com/JasonFreeLab/HiSTBLinuxV100R005C00SPC060)（海思 CV200 公开 BSP 参考）
- [国科微 GK6323V100C 硬件与设备仓库](https://github.com/HiSilicon-Development/GK6323V100C)
- [HiSilicon-Development FFmpeg 仓库](https://github.com/HiSilicon-Development/FFmpeg) · [官方 FFmpeg 9.1](https://ffmpeg.org/download.html#releases)
