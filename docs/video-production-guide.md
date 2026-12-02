# 竖版产品宣传片制作流程

一份可复用的流水线说明，提炼自 LagLens 的两条成片：快手中文版和 YouTube 英文版。两条片子共用同一套代码，只换文案、配音和字体。

适用场景：桌面软件 / 工具类产品的 30–60 秒竖版宣传片，需要中英多语言版本、需要批量换平台重出。

## 0. 产出物

每条片子交付三件套，命名统一：

```
<product>-<platform>-<lang>-1080x1920.mp4          成片
<product>-<platform>-<lang>-cover-1080x1920.png    封面
<product>-<platform>-<lang>.md                     标题 / 描述 / 标签 / 分镜
```

多语言按目录分：

```
video/
├── README.md
├── zh/   中文版
└── en/   英文版
```

源码放在独立的 `video-src/`（或任意不和成片混在一起的位置），保证任何人拿到脚本加 `timeline.json` 就能重出片子。不要把生成脚本只留在临时目录，否则换机器就失效。

## 1. 先定规格

| 平台 | 画幅 | 分辨率 | 帧率 | 说明 |
| --- | --- | --- | --- | --- |
| 快手 | 9:16 | 1080×1920 | 30 | 竖版信息流 |
| 抖音 | 9:16 | 1080×1920 | 30 | 同一条可直接复用 |
| 视频号 | 9:16 | 1080×1920 | 30 | 同一条可直接复用 |
| YouTube Shorts | 9:16 | 1080×1920 | 30 | 上限 3 分钟 |
| YouTube 常规 | 16:9 | 1920×1080 | 30 | 需要另排一版，不要硬裁 |

平台规则会变，上传前以官方要求为准。9:16 的片子放到桌面 16:9 播放器里必然左右留黑边，这是画幅决定的，不是导出问题；要桌面观看体验就单独做 16:9 布局。

统一参数：

- 视频：H.264 High、`yuv420p`、CRF 18、GOP 2 秒
- 音频：AAC 192 kbps、48 kHz、立体声
- 响度：约 −14 LUFS，真峰值 ≤ −1 dBFS
- 容器：MP4 + `+faststart`

## 2. 文案与分镜：timeline.json 是唯一事实源

所有时间、字幕、旁白都写在 JSON 里，画面代码只读不写。改文案不用碰渲染逻辑。

```json
{
  "total": 48.618,
  "fps": 30,
  "width": 1080,
  "height": 1920,
  "scenes": [
    {
      "id": "s1",
      "kicker": "01  THE PROBLEM",
      "headline": "Task Manager can't\ncatch the freeze",
      "vo": "Your PC freezes. By the time Task Manager opens, everything looks normal again.",
      "sub": "Your PC freezes. By the time Task Manager\nopens, everything looks normal again.",
      "min": 5.2,
      "audio": 4.968,
      "start": 0.0,
      "dur": 6.218,
      "vo_at": 0.62
    }
  ]
}
```

字段分工：

- `kicker` / `headline`：屏幕上的大标题，`\n` 手动换行
- `vo`：给 TTS 的纯文本，不要带换行和括号说明
- `sub`：烧进画面的字幕，换行由人控制，保证每行不超宽
- `min`：该镜头最短时长，用于控制节奏
- `audio` / `start` / `dur` / `vo_at`：由脚本回填，不要手写

时长规则（实测好用）：

```python
scene["dur"] = max(scene["min"], scene["audio"] + 1.15)
scene["vo_at"] = 0.62
```

即旁白结束后留约 1.15 秒收尾，旁白在镜头开始 0.62 秒后进入，给画面留出落版时间。

45–50 秒的节奏参考（本片实际结构）：

| 段落 | 时长 | 作用 |
| --- | --- | --- |
| 开场钩子 | 0–6 s | 抛痛点，一句话说清"你遇到过" |
| 是什么 | 6–12 s | 品牌落版加一句话定位 |
| 核心能力 1 | 12–19 s | 最想让人记住的那个功能 |
| 核心能力 2 | 19–26 s | 第二个功能，配可交互演示 |
| 核心能力 3 | 26–33 s | 第三个功能，收束信息量 |
| 信任 / 差异点 | 33–40 s | 隐私、轻量、无广告之类 |
| 行动号召 | 40–49 s | 平台、获取方式、一句 slogan |

## 3. 配音：edge-tts 逐镜头生成

用 `edge-tts` 免费合成，按镜头切分而不是整段合成，方便单独重录某一句、也方便对齐时间轴。

```python
import asyncio
import edge_tts

VOICE = {
    "zh": ("zh-CN-YunxiNeural", "+15%", "-1Hz"),
    "en": ("en-US-AndrewNeural", "+6%", "+0Hz"),
}

async def tts(text, out, lang):
    voice, rate, pitch = VOICE[lang]
    for attempt in range(4):
        try:
            comm = edge_tts.Communicate(text, voice, rate=rate, pitch=pitch, volume="+0%")
            await comm.save(str(out))
            if out.exists() and out.stat().st_size > 4096:
                return
        except Exception as exc:
            print(f"tts retry {attempt + 1}: {exc}")
        await asyncio.sleep(1.2 + attempt)
    raise RuntimeError("tts failed: " + text)
```

要点：

- 网络服务会偶发失败，必须重试并校验文件大小，别把 0 字节当成功
- 生成 mp3 后统一转 48 kHz 单声道 wav，后面混音只处理 wav
- 中文默认 +10% 到 +15% 语速更适合短视频；英文 +5% 到 +8%，再快就听不清
- 数字、版本号、斜杠会被读错：`10 / 11` 写成 `10 and 11`，`v1.0.4` 写成 `version 1.0.4`
- 中英各用一份 `timeline.json`，字幕长度完全不同，不要机翻后直接套用

## 4. 配乐与音效：能合成就不找素材

本片配乐是 numpy 直接合成的，零版权风险、零外部依赖、可无限延长：

- 4 个和弦循环铺底（低音加三和弦，带缓慢 LFO）
- 55 Hz 低频 drone，很轻，只负责厚度
- 低通白噪声做空气感声场
- 每小节一次低频心跳
- 每个镜头切换点叠一个 whoosh

混音比例（实测可用）：

```python
music *= 0.9
music = music / np.max(np.abs(music)) * 0.58   # 配乐峰值
bed = music * 0.20                              # 铺底再压约 -14 dB
mix[:, 0] = voice + bed[:, 0]
mix[:, 1] = voice + bed[:, 1]
mix = np.clip(mix, -0.98, 0.98)
```

人声单声道居中，配乐立体声铺底，人声不会被淹没。最后输出 48 kHz / 16-bit / 立体声 WAV。

如果一定要用现成音乐：选可商用授权，把授权来源记进 `video/<lang>/CREDITS.md`，并同样压到人声之下。

## 5. 画面：Pillow 逐帧绘制

不用剪辑软件，用代码画每一帧。好处是版本可控、改一句文案全片重出、多语言几乎零成本。

基本结构：

```python
W, H, FPS = 1080, 1920, 30

BG = (16, 18, 23)
TEXT = (233, 235, 239)
ACCENT = (91, 157, 255)
WARN = (255, 159, 69)
DANGER = (255, 92, 92)
OK = (76, 208, 125)
```

五个必须遵守的规则：

1. 静态层只画一次。背景、网格、噪点预生成成一张图，每帧 `copy()` 后只叠加动态元素，速度能差 5 到 10 倍。
2. 动效只有位移和透明度。`ease_out` / `ease_in_out` 加 `fade_window` 足够，别上复杂粒子。
3. 一个镜头一个主色。全场统一深色底加单一强调色，观众才不会觉得花。
4. 字幕单独一层，固定位置、固定字号、手动换行，不依赖自动折行。
5. 字体显式指定文件。`msyh.ttc`（中文）、`segoeui.ttf`（英文）、`CascadiaMono.ttf`（等宽数字）。换机器前先确认字体存在，或者把字体随项目一起放。

竖版安全区（1080×1920）：

- 左右各留 ≥ 60 px，关键内容不要贴边
- 顶部 0–180 px 会被平台标题条盖住
- 底部 1550–1920 px 会被标题、按钮、进度条遮挡，字幕主体放在 1500 px 以上
- 右侧 120 px 留给点赞和评论按钮

字幕建议：中文每行 ≤ 18 字、最多 2 行；英文每行 ≤ 42 字符、最多 2 行。字幕烧进画面而不是挂软字幕，因为短视频平台的自动字幕对中英混排和术语识别很差。

## 6. 编码：rawvideo 管道直推 ffmpeg

Pillow 画完直接以 `rgb24` 原始帧写进 ffmpeg 的 stdin，不落地中间帧，磁盘和 IO 都省。

```python
import subprocess
import imageio_ffmpeg

FFMPEG = imageio_ffmpeg.get_ffmpeg_exe()

cmd = [
    FFMPEG, "-y", "-hide_banner", "-loglevel", "warning",
    "-f", "rawvideo", "-pix_fmt", "rgb24",
    "-s", f"{W}x{H}", "-r", str(FPS), "-i", "-",
    "-i", str(AUDIO_WAV),
    "-af", "loudnorm=I=-14:TP=-1.0:LRA=11,afade=t=out:st=47.3:d=1.3",
    "-c:v", "libx264", "-preset", "slow", "-crf", "18",
    "-profile:v", "high", "-level", "4.1", "-pix_fmt", "yuv420p",
    "-g", "60", "-keyint_min", "60", "-sc_threshold", "0",
    "-maxrate", "9M", "-bufsize", "18M",
    "-c:a", "aac", "-b:a", "192k", "-ar", "48000", "-ac", "2",
    "-movflags", "+faststart", "-shortest",
    str(out_path),
]

proc = subprocess.Popen(cmd, stdin=subprocess.PIPE)
for i in range(int(round(TOTAL * FPS))):
    proc.stdin.write(frame_at(i / FPS).tobytes())
    if i % 120 == 0:
        print(f"frame {i}", flush=True)
proc.stdin.close()
if proc.wait() != 0:
    raise SystemExit("ffmpeg failed")
```

参数为什么这么选：

- `-crf 18`：深色 UI 画面用 18 足够干净，20 开始出现渐变带
- `-preset slow`：离线渲染，多花 CPU 换体积
- `-g 60 -keyint_min 60 -sc_threshold 0`：固定 2 秒一个关键帧，平台拖动预览更稳
- `-maxrate 9M -bufsize 18M`：防止复杂镜头码率飙高触发平台二次压缩
- `+faststart`：moov 前置，网页端可以边下边播
- `-shortest`：音轨比视频长时自动截断
- `afade` 收尾：避免最后一声被硬切断

单遍 `loudnorm` 已经够用（本片实测 −14.2 LUFS / 真峰值 −0.9 dBFS）。要更精确就做两遍：先 `print_format=json` 测出 `input_i` / `input_tp` / `input_lra`，第二遍用 `measured_I` 等参数做静态归一化。

## 7. 封面：复用渲染函数，不另做图

封面和成片同源，风格一定一致：

```python
frame_at(8.2).save(out_dir / "xxx-cover-1080x1920.png")
```

选帧原则：取第 2 个镜头的主视觉帧（品牌落版加一句定位），既不是黑屏开场，也不是信息最密的功能页。封面文字控制在 12 字以内，缩略图尺寸下还能读。

## 8. 质检：出片前必过

```powershell
# 1. 能不能完整解码 + 看真实参数
ffmpeg -hide_banner -i out.mp4 -f null NUL

# 2. 抽关键帧肉眼看
ffmpeg -hide_banner -y -ss 4  -i out.mp4 -frames:v 1 chk_4.png
ffmpeg -hide_banner -y -ss 22 -i out.mp4 -frames:v 1 chk_22.png
ffmpeg -hide_banner -y -ss 45 -i out.mp4 -frames:v 1 chk_45.png

# 3. 实测响度
ffmpeg -hide_banner -i out.mp4 -af loudnorm=I=-14:TP=-1:LRA=11:print_format=json -f null NUL
```

检查清单：

- 分辨率 1080×1920、30 fps、时长与 `timeline.total` 一致（误差小于 0.1 s）
- 视频 `h264 / yuv420p / High`，音频 `aac / 48000 Hz / stereo`
- 真峰值 ≤ −1 dBFS，整体响度 −14 到 −16 LUFS
- 首帧不是黑屏，末帧停在行动号召上
- 镜头切换处字幕不重叠、不跳字
- 字幕底部不被平台 UI 遮挡
- 文件名、语言、平台三者对得上，别把英文版传到快手中文号

## 9. 换项目怎么复用

把 `style.py`、`render_video.py`、`build_assets.py`、`timeline.json` 四个文件带走，改这几处即可：

1. `W / H / FPS`：换平台画幅
2. 调色板常量：换品牌色
3. `SCENES`：换成新产品的 7 段文案
4. `VOICE`：换语言和音色
5. `PANEL_*`：换成新产品截图，或按截图重绘面板
6. `OUT_DIR` 和输出文件名

多语言的做法：一套渲染代码加两份 `timeline.json`。不要做"中文字幕加英文配音"的双语版，信息密度会翻倍，两边都不好看。

## 10. 踩过的坑

| 坑 | 表现 | 处理 |
| --- | --- | --- |
| TTS 静默失败 | 生成 0 字节仍返回成功 | 校验文件大小加重试 4 次 |
| 数字读法 | `10 / 11` 读成"十除以十一" | 旁白文本改写成口语 |
| 字幕自动折行 | 长句溢出画面 | 手动 `\n`，按字符数断行 |
| 字体缺失 | 英文片里中文变方块 | 显式指定字体文件，跨机器先检查 |
| 帧管道死锁 | 渲染到一半卡住 | ffmpeg 输出不要 `PIPE`，用 `loglevel warning` |
| 渐变带 | 深色背景出现色阶 | CRF 降到 16，或加极轻噪点抖动 |
| 画面比音频短 | 结尾被切 | `-shortest` 加音频淡出 |
| 双语字幕 | 中英各两行，读不过来 | 分语言出独立成片 |
| 界面语言不一致 | 产品只有中文 UI，英文片却用英文面板 | 要么先做 UI 本地化，要么在简介里注明面板为演示重绘 |
| 大文件进 Git | 单条 20 MB 以上，推一次就下不来 | 成片默认不跟踪，或走 Release / 对象存储 |

## 11. 附：最小可跑骨架

```python
# render.py — 只依赖 pillow / numpy / imageio-ffmpeg
import json, subprocess
from pathlib import Path
import imageio_ffmpeg
from PIL import Image, ImageDraw, ImageFont

ROOT = Path(__file__).resolve().parent
W, H, FPS = 1080, 1920, 30
TL = json.loads((ROOT / "timeline.json").read_text(encoding="utf-8"))
FFMPEG = imageio_ffmpeg.get_ffmpeg_exe()

font_path = Path(r"C:\Windows\Fonts\msyhbd.ttc")
if not font_path.exists():
    raise SystemExit(f"font missing: {font_path}")

bg = Image.new("RGB", (W, H), (16, 18, 23))

def frame_at(t):
    frame = bg.copy()
    d = ImageDraw.Draw(frame)
    scene = next(s for s in TL["scenes"] if t < s["start"] + s["dur"])
    d.multiline_text((90, 300), scene["headline"], font=ImageFont.truetype(str(font_path), 84),
                     fill=(233, 235, 239), spacing=18)
    d.multiline_text((90, 1500), scene["sub"], font=ImageFont.truetype(str(font_path), 40),
                     fill=(210, 214, 222), spacing=14)
    return frame

out = ROOT / "out.mp4"
cmd = [FFMPEG, "-y", "-loglevel", "warning",
       "-f", "rawvideo", "-pix_fmt", "rgb24", "-s", f"{W}x{H}", "-r", str(FPS), "-i", "-",
       "-i", str(ROOT / "audio" / "mix_raw.wav"),
       "-af", "loudnorm=I=-14:TP=-1.0:LRA=11",
       "-c:v", "libx264", "-preset", "slow", "-crf", "18",
       "-profile:v", "high", "-pix_fmt", "yuv420p",
       "-c:a", "aac", "-b:a", "192k", "-ar", "48000", "-ac", "2",
       "-movflags", "+faststart", "-shortest", str(out)]

proc = subprocess.Popen(cmd, stdin=subprocess.PIPE)
for i in range(int(TL["total"] * FPS)):
    proc.stdin.write(frame_at(i / FPS).tobytes())
proc.stdin.close()
raise SystemExit(proc.wait())
```

骨架只负责能出片，标题动效、进度条、字幕框、面板插图都在 `style.py` 里按需叠加。
