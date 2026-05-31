# 🎬 萌萌的知识库 - 剪辑师技能手册

> 来源：E:\Knowledge\ 知识库 | 最后更新：2026-04-17

---

## 📋 技能总览

| 分类 | 技能数 | 核心能力 |
|------|--------|----------|
| 🎬 视频处理 | 5 | 转码、剪辑、字幕、帧提取、素材下载 |
| 🎨 图像处理 | 4 | 调色板、图像优化、ImageMagick、达芬奇 DCTL |
| **合计** | **10** | 完整的影视后期工作流 |

---

## 🎬 视频处理核心技能

### 1. FFmpeg 视频处理 (ffmpeg-cli / ffmpeg-video-editor)

**快速命令速查：**

| 任务 | 命令 |
|------|------|
| 剪切视频 | `ffmpeg -ss START -i input.mp4 -t DURATION -c copy output.mp4` |
| 合并视频 | `ffmpeg -f concat -i filelist.txt -c copy output.mp4` |
| 提取音频 | `ffmpeg -i video.mp4 -vn -acodec mp3 output.mp3` |
| 生成缩略图 | `ffmpeg -i video.mp4 -ss 00:00:10 -vframes 1 frame.jpg` |
| 创建 GIF | `ffmpeg -i video.mp4 -ss 00:00:10 -t 5 -vf "fps=15,scale=480:-1" output.gif` |
| 格式转换 | `ffmpeg -i input.avi -c:v libx264 -crf 23 output.mp4` |
| 调整速度 | `ffmpeg -i input.mp4 -filter:v "setpts=2.0*PTS" output.mp4` |
| 添加水印 | `ffmpeg -i video.mp4 -i logo.png -filter_complex "overlay=W-10:10" output.mp4` |

**质量参数指南：**
- CRF 18-20：最高质量（接近无损）
- CRF 23：良好质量（推荐默认）
- CRF 28-32：重度压缩（WhatsApp/邮件）
- 编码器：H.264 (libx264) 兼容性最好

---

### 2. 平台规范速查

| 平台 | 比例 | 分辨率 | 时长 | 文件大小 |
|------|------|--------|------|----------|
| **YouTube** | 16:9 | 1920x1080 | 12小时 | 256GB |
| **YouTube Shorts** | 9:16 | 1080x1920 | 60秒 | 无限制 |
| **TikTok** | 9:16 | 1080x1920 | 3分钟 | 287MB |
| **Instagram Reels** | 9:16 | 1080x1920 | 90秒 | 250MB |
| **WhatsApp** | 任意 | 720p | 3分钟 | **64MB** |

---

### 3. 字幕工作流 (video-subtitles)

**生成字幕：**
```bash
# 生成 SRT 文件
./scripts/generate_srt.py video.mp4 --srt

# 烧录字幕到视频
./scripts/generate_srt.py video.mp4 --srt --burn

# 翻译 + 烧录
./scripts/generate_srt.py video.mp4 --srt --burn --translate en
```

**样式字幕（TikTok/Reels 风格）：**
```bash
ffmpeg -i video.mp4 -vf "subtitles=captions.srt:force_style='FontSize=32,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,Outline=2'" output.mp4
```

---

### 4. 帧提取 (video-frames)

```bash
# 提取第一帧
./scripts/frame.sh video.mp4 --out /tmp/frame.jpg

# 提取指定时间戳
./scripts/frame.sh video.mp4 --time 00:00:10 --out /tmp/frame-10s.jpg
```

---

### 5. 素材下载 (video-transcript-downloader)

```bash
# 获取字幕文本
./scripts/vtd.js transcript --url 'https://...'

# 下载视频
./scripts/vtd.js download --url 'https://...' --output-dir ~/Downloads

# 下载音频
./scripts/vtd.js audio --url 'https://...' --output-dir ~/Downloads
```

---

## 🎨 图像 & 调色核心技能

### 6. 达芬奇 Resolve DCTL 色彩科学 (primattography-color-science)

**核心能力：**
- DCTL 编程（像素/转场变换）
- 色彩空间转换（ACES、sRGB、Rec.709）
- 色调映射（S-curve、HLG、PQ）
- 镜头畸变校正
- GPU 优化

**常用色彩转换矩阵：**
```c
// sRGB to Linear
float3 srgb_to_linear(float3 c) {
    return (c <= 0.04045) ? c / 12.92 : pow((c + 0.055) / 1.055, 2.4);
}

// Linear to sRGB
float3 linear_to_srgb(float3 c) {
    return (c <= 0.0031308) ? c * 12.92 : 1.055 * pow(c, 1.0/2.4) - 0.055;
}
```

---

### 7. 调色板提取 (color-palette)

```bash
# 提取 5 种主色
python3 scripts/extract_palette.py photo.jpg

# 提取 8 种颜色 + 生成色板图
python3 scripts/extract_palette.py photo.jpg -n 8 --output palette.png
```

---

### 8. ImageMagick 图像处理

```bash
# 去除背景
./scripts/remove-bg.sh icon.png icon-clean.png 20

# 调整大小
convert input.jpg -resize 1920x1080 output.jpg

# 格式转换 + 压缩
convert input.png -quality 85 output.webp

# 加水印
convert base.jpg logo.png -gravity southeast -composite output.jpg

# 调色
convert input.jpg -modulate 100,150,100 output.jpg  # 饱和度 +50%
convert input.jpg -brightness-contrast 10x0 output.jpg  # 亮度 +10
```

---

### 9. 图像工作流 (image)

**格式选择指南：**
| 内容类型 | 推荐格式 | 备用格式 |
|----------|----------|----------|
| 照片 | WebP / AVIF | JPEG |
| 截图/UI | PNG / 无损 WebP | - |
|  Logo/图标 | SVG | PNG |
| 透明背景 | PNG / WebP | - |
| 动图 | WebP / MP4 | GIF |

**文件大小预算：**
- Hero 图片：< 200KB
- 内容图片：< 100KB
- 缩略图：< 30KB
- 栅格图标：< 5KB

---

### 10. 完整工作流程模板

#### 模板 A：YouTube 视频 → 多平台分发

```
1. [分析] ffprobe 检查原始素材
2. [剪辑] 剪切关键片段
3. [调色] 应用 LUT 或手动调色
4. [字幕] Whisper 转写 → SRT → 烧录
5. [平台适配]
   - YouTube: 16:9, H.264, -movflags +faststart
   - TikTok: 9:16, 1080x1920, CRF 23
   - Instagram: 按 Reels/Feed/Story 要求导出
6. [压缩] 按各平台限制调整
```

#### 模板 B：竖屏短视频制作

```bash
# 1. 提取竖屏片段
ffmpeg -i long_video.mp4 -ss 00:05:30 -t 60 \
  -vf "crop=ih*9/16:ih" -c:v libx264 -crf 23 short.mp4

# 2. 添加字幕
ffmpeg -i short.mp4 -vf "subtitles=captions.srt" subtitled.mp4

# 3. 优化文件大小
ffmpeg -i subtitled.mp4 -c:v libx264 -crf 23 -c:a aac -b:a 128k tiktok.mp4
```

#### 模板 C：音频提取 + 转写

```bash
# 1. 提取音频
ffmpeg -i video.mp4 -vn -acodec pcm_s16le -ar 16000 audio.wav

# 2. 转写（需要 Whisper）
whisper audio.wav --model medium --output_format srt

# 3. 生成字幕视频
ffmpeg -i video.mp4 -vf "subtitles=audio.srt" captioned.mp4
```

---

## 🔧 常见问题处理

| 问题 | 解决方案 |
|------|----------|
| 视频太大发不出去 | `ffmpeg -i input.mp4 -vf "scale=720:-2" -crf 28 output.mp4` |
| 视频方向错误 | `ffmpeg -i wrong.mp4 -vf "transpose=1" fixed.mp4` |
| 音频太小声 | `ffmpeg -i video.mp4 -af "volume=2" output.mp4` |
| 需要去除静音片段 | 使用 silenceremove 滤镜 |
| GIF 太大 | 用 WebP 替代 GIF |
| Logo 背景需要透明 | `./scripts/remove-bg.sh logo.png logo_transparent.png` |

---

## 📚 必读文档

| 文档 | 位置 | 用途 |
|------|------|------|
| platforms.md | skills/video/ | 各平台详细规范 |
| workflows.md | skills/video/ | 完整工作流程模板 |
| commands.md | skills/image/ | 详细命令示例 |
| SKILL.md | 各技能目录 | 完整技能说明 |

---

*本手册由萌萌整理 | 最后更新：2026-04-17*
*💕 来自影视飓风的十年资深剪辑师/调色师*
