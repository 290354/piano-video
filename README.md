# 夜曲计划 · Nocturne Project

**曲子由代码写成，画面由代码逐帧绘制。** 没有 AI 视频模型，没有现成画面素材——每一个音符来自同一份 `score.json`，每一帧画面由 `drawFrame(t)` 这个时间纯函数画出。

这是一个每天产出钢琴曲视频的仓库：截至 2026-12-05 已有 **21 首每日曲 + 3 首重写 + 1 部长篇组曲**，并把前 21 首的真实素材编织成一部 11 乐章的长篇作品 **《二十一夜》**。

| 成片规格 | 值 |
| --- | --- |
| 分辨率 / 帧率 | 1920×1080 / 30 fps |
| 编码 | H.264 High + AAC 192k |
| 母带 | −14 LUFS（真峰 ≤ −1.5 dBFS） |
| 音源 | Salamander Grand Piano V3 |
| 画面 | 夜空、浮尘、下落音符、琴键、打击光晕、倒影、暗角、颗粒、标题——逐帧绘制 |

> **视频走 [Releases](https://github.com/290354/piano-video/releases)**，不进 git；仓库里保留乐谱、元数据、谱面与封面。

---

## 最新：长篇组曲《二十一夜》★

把 21 首每日曲的**动机、调性、织体真实引用**，用统一的主导动机与调性骨架编织成一部约 9 分钟的 11 乐章组曲，而非简单拼接。完整介绍见 [`out/suite-20261205/README.html`](out/suite-20261205/README.html)。

| 项 | 值 |
| --- | --- |
| 调性 / 速度 | E 小调 · 78 BPM |
| 篇幅 | 176 小节 / 2064 音符 / 537 s / 170.8 MB |
| 结构 | 11 个「夜」+ 11 个过渡段；主导动机 `[0,4,2,1]` 以 **P / I / R / RI** 四形贯穿 |
| 调性布局 | 第 Ⅶ 夜 **B♭ 小调**（与主调三全音远关系转调）作高潮，尾声 **C 大调**渐进收束（不落回主调） |
| 对位 | 第 Ⅲ/Ⅵ/Ⅶ/Ⅸ 夜有独立第二声部（卡农、倒影、紧接） |
| 织体 | 8 种：`nocturne` `arpeggio` `waltz2` `block` `ostinato` `pulse` `counter` `drone` |
| 评审 | critic2 **92.7** · critic3 **90.9** · critic4 **90.3**（三项全过门槛 85/85/80） |
| 结尾 | `ring`（非 fade） |
| 谱面 | 18 页双谱表，含力度 / 踏板 / 演奏法 |

成片：[suite-20261205](https://github.com/290354/piano-video/releases/tag/suite-20261205)

---

## 作品一览

视频均在 Release，谱面与元数据在仓库。日期为发布日。

### 每日曲（21 首，2026-11-14 → 12-04）

| 日期 | 曲名 | 调性 | Release |
| --- | --- | --- | --- |
| 11-14 | 晨雾 | E 小调 · 66 BPM · 16 小节 | [daily-20261114](https://github.com/290354/piano-video/releases/tag/daily-20261114) |
| 11-15 | 露水 | G 小调 · 64 BPM · 22 小节 | [daily-20261115](https://github.com/290354/piano-video/releases/tag/daily-20261115) |
| 11-16 | 旧信 | A 小调 · 60 BPM · 23 小节 | [daily-20261116](https://github.com/290354/piano-video/releases/tag/daily-20261116) |
| 11-17 | 窄巷 | C 小调 · 108 BPM · 23 小节 | [daily-20261117](https://github.com/290354/piano-video/releases/tag/daily-20261117) |
| 11-18 | 海雾 | 升F 小调 · 72 BPM · 24 小节 | [daily-20261118](https://github.com/290354/piano-video/releases/tag/daily-20261118) |
| 11-19 | 灯塔 | 降B 小调 · 58 BPM · 22 小节 | [daily-20261119](https://github.com/290354/piano-video/releases/tag/daily-20261119) |
| 11-20 | 归鸟 | D 小调 · 68 BPM · 24 小节 | [daily-20261120](https://github.com/290354/piano-video/releases/tag/daily-20261120) |
| 11-21 | 灯河 | B 小调 · 68 BPM · 24 小节 | [daily-20261121](https://github.com/290354/piano-video/releases/tag/daily-20261121) |
| 11-22 | 雪信 | 升C 小调 · 82 BPM · 32 小节 | [daily-20261122](https://github.com/290354/piano-video/releases/tag/daily-20261122) |
| 11-23 | 雨檐 | G 小调 · 82 BPM · 32 小节 | [daily-20261123](https://github.com/290354/piano-video/releases/tag/daily-20261123) |
| 11-24 | 霜阶 | 升F 小调 · 84 BPM · 32 小节 | [daily-20261124](https://github.com/290354/piano-video/releases/tag/daily-20261124) |
| 11-25 | 雾港 | A 和声小调 · 92 BPM · 32 小节 | [daily-20261125](https://github.com/290354/piano-video/releases/tag/daily-20261125) |
| 11-26 | 玻璃潮 | 升C 多利亚 · 108 BPM · 32 小节 | [daily-20261126](https://github.com/290354/piano-video/releases/tag/daily-20261126) |
| 11-27 | 流沙 | A 多利亚 · 122 BPM · 32 小节 | [daily-20261127](https://github.com/290354/piano-video/releases/tag/daily-20261127) |
| 11-28 | 磁 极 | E 小调 · 112 BPM · 34 小节 | [daily-20261128](https://github.com/290354/piano-video/releases/tag/daily-20261128) |
| 11-29 | 拱 桥 | A 多利亚 · 108 BPM · 32 小节 | [daily-20261129](https://github.com/290354/piano-video/releases/tag/daily-20261129) |
| 11-30 | 余 烬 | 升C 小调 · 84 BPM · 31 小节 | [daily-20261130](https://github.com/290354/piano-video/releases/tag/daily-20261130) |
| 12-01 | 象 牙 与 霜 | E 小调 · 72 BPM · 36 小节 | [daily-20261201](https://github.com/290354/piano-video/releases/tag/daily-20261201) |
| 12-02 | 折 光 | 升F 小调 · 88 BPM · 34 小节 | [daily-20261202](https://github.com/290354/piano-video/releases/tag/daily-20261202) |
| 12-03 | 弧 光 | 降B 小调 · 92 BPM · 34 小节 | [daily-20261203](https://github.com/290354/piano-video/releases/tag/daily-20261203) |
| 12-04 | 远 桥 | F 小调 · 84 BPM · 34 小节 | [daily-20261204](https://github.com/290354/piano-video/releases/tag/daily-20261204) |
| 12-05 | 变 奏 之 夜 | 降B 小调 · 92 BPM · 33 小节 · 1:06 | [daily-20261205](https://github.com/290354/piano-video/releases/tag/daily-20261205) |

### 重写的三首（↻，2026-11-21）

前八首被指出织体单一、动机平淡、和声保守，量化后三条都成立：178 个和弦里七和弦 **0 个**，每个低音都落在第 1 拍，动机只出现原形。根因在管线——`score_loader.py` 只认三和弦与属七，其余和弦被静默降级；`critic.py` 的和声/织体/低音/节奏权重为 0。三处已改，三首新作各针对一条：

| 曲 | 针对 | 做法 | critic2 |
| --- | --- | --- | --- |
| 铁轨 ↻ | 织体 | 4 种 pattern 轮换 5 段；低音走 D–C–B–A–G–A 级进线条，不在第 1 拍 | 98.9 |
| 三月的信 ↻ | 动机 | 一个 4 音动机用原形/倒影/逆行/逆行倒影 4 形，出现 7 次 | 98.9 |
| 铜与霜 ↻ | 和声 | 降 II、导减七、副属 V/iv、maj7#11；力度曲线 0.62→1.00→0.44 | 97.0 |

同一标准下旧八首是 34.8–50.7。Release：[rework-tracks](https://github.com/290354/piano-video/releases/tag/rework-tracks) · [rework-letter](https://github.com/290354/piano-video/releases/tag/rework-letter) · [rework-brass](https://github.com/290354/piano-video/releases/tag/rework-brass)。旧八首的音频与谱面未改动，事件哈希逐位校验过。

### 起点：A 小调夜曲（v1 基线）

仓库最初的单曲：74.3 s，A 小调 72 BPM，239 个音符事件，结构 引子→A→B→A′→尾声。封面 [`cover.jpg`](cover.jpg) 留存。它确立了「画面跟着拍点走、音乐自己合成、母带压到 −14 LUFS」的基本方法。

> v2 修正：初版把 44.1 kHz 采样当成 48 kHz 使用，整体低了约 1.5 个半音；现已修正，A1 实测 54.93 Hz（理论 55.00），画面未变。

---

## 引擎：从「写一版就渲」到「候选 + 评审」

这个仓库的核心不是某首曲子，而是一条可重复、有选择压力的流水线。

| 阶段 | 做法 |
| --- | --- |
| v1 | 写一版就渲染，语法不变、只换参数——听感像同一首曲子的第 N 个实例 |
| v2 | 乐谱能写段落（`sections` 给每段独立织体与力度）；速度可插值与渐慢（`tempo.map` / `tempo.rit`）；左手有声部进行（`voicing: "lead"`）；每天写 6 个候选，`critic.py` 按 8 项指标打分，只渲赢家 |
| v3 | 三套专项评审器 `critic2` / `critic3` / `critic4` + 22 条作曲约定，从动机、调性布局、桥接、对位、距离等维度把关；长篇套曲也走同一套评审 |

**`critic.py`（v2，8 项）**：级进率、音域、音高多样性、力度层次、段落密度对比、动机重复、对旧作的新颖度、终止式。衡量结构是否立得住，不衡量好不好听。

**v3 三评审器**（门槛 85 / 85 / 80）：

| 评审器 | 维度 |
| --- | --- |
| `critic2` | 动机辨识、动机变形、音程多样、音域、力度层次、织体变化、低音独立、和声色彩、离调密度、密度对比、终止式、新颖度 |
| `critic3` | 桥接（段界过渡）、动机发展、张力曲线、表情层 |
| `critic4` | 曲式、对位、声部距离 |

作曲约定见 [`pipeline/scores/README.md`](pipeline/scores/README.md)（22 条）。

---

## 工作流

`pipeline/` 是一条命令从零到成片的流水线。

```bash
# 冒烟测试：4 秒，约 30 秒出结果
python3 pipeline/make.py --preview 4 --out /tmp/probe.mp4

# 成片：1080p，默认内置夜曲乐谱
python3 pipeline/make.py --out out/nocturne.mp4

# 换一首曲子：写 score.json，其余不用动
python3 pipeline/make.py --score pipeline/scores/waltz.json --out out/waltz.mp4

# 4K、更慢、降两个半音
python3 pipeline/make.py --bpm 64 --transpose -2 --scale 2 --out out/nocturne_4k.mp4

# 评审候选
python3 pipeline/critic2.py --history scores score.json
python3 pipeline/critic3.py score.json
python3 pipeline/critic4.py score.json

# 出谱：score.json → MusicXML → PDF / MSCZ（需 MuseScore）
python3 tools/make_sheet.py score.json sheet/out.musicxml
```

| 阶段 | 文件 | 做什么 |
| --- | --- | --- |
| 采样 | `assets/samples/*.ogg` | Salamander 30 个采样，首次运行自动解码为 wav |
| 作曲 | `compose.py` | 内置夜曲乐谱，或 `--score` 读外部 JSON |
| 合成 | `compose.py` | 按音高重采样、力度控音量与亮度、踏板包络、卷积混响 |
| 母带 | `make.py` | EQ + 淡出 + 两遍 loudnorm 到 −14 LUFS |
| 画面 | `scene.js` | `drawFrame(t)` 是时间的纯函数：夜空、浮尘、下落音符、琴键、光晕、倒影、暗角、颗粒、标题 |
| 编码 | `render.py` | 无头 Chromium 逐帧截图 → image2pipe → x264 / aac |
| 封面 | `make.py` | 抽取指定秒的帧 |
| 评审 | `critic*.py` | 三套专项评审器 + 8 项基础评审 |
| 出谱 | `tools/make_sheet.py` | `score.json` → 双谱表 MusicXML，MuseScore 转 PDF / MSCZ |

### 让模型现写一首

不必改 Python。读 [`pipeline/scores/README.md`](pipeline/scores/README.md)，写一份 JSON：

```json
{
  "key": "D", "mode": "minor", "meter": [3, 4], "bpm": 96,
  "pattern": "waltz",
  "chords": ["Dm", "Gm", "A", "Dm"],
  "melody": [[0, 0, 1.5, 4, 0, 0.78], [0, 1.5, 1, 2, 1, 0.72]]
}
```

`melody` 的六元组是 `[小节, 拍, 时值, 音级, 八度, 力度]`。音级是**音阶级数**（0 = 主音），不是半音；落在拍上不协和的音会自动吸附到当前小节的和弦音，所以粗写也不会刺耳。左手由 `pattern` 生成。曲名、调性、BPM、键盘音域都跟着 score 走。复杂作品（如长篇组曲）还会用到 `sections` / `motif` / `motifForms` / `counter` / `left` / `expression` / `tempo` 等字段，详见格式说明与 [`scores/`](scores/) 里的真实谱例。

---

## 目录结构

```
README.md
cover.jpg                 最初单曲的片头封面
tight.mss                 MuseScore 紧凑谱面样式
out/                      每件作品的产出（score.json / meta.json / 视频 / 谱面）
  20261114/ … 20261205/   22 首每日曲
  suite-20261205/         长篇组曲（含 README.html、sheet/）
scores/                   每日曲与重写曲的乐谱源文件（*.json）
pipeline/
  make.py                 总入口：合成 + 母带 + 画面 + 编码 + 封面
  compose.py              乐谱（内置）+ 合成引擎
  score_loader.py         外部 score.json → 音符事件
  scene.js                画面（drawFrame(t)）
  render.py               截帧编码
  critic.py               8 项基础评审
  critic2.py / 3 / 4      三套专项评审器
  scores/                 乐谱格式说明 + 示例
  assets/samples/         Salamander 采样（ogg）
  README.md               流水线细节
sheet/                    前 8 首每日曲 + 3 首重写曲的双谱表乐谱
tools/
  make_sheet.py           score.json → 五线谱
  motif.py                动机形态工具
  write_v2.py / write_v3.py  谱例生成脚本
```

前 8 首每日曲与 3 首重写曲的双谱表乐谱在 [`sheet/`](sheet/)：`.pdf` 直接看或打印，`.mscz` 用 MuseScore Studio 打开可编辑，`.musicxml` 可导入 Sibelius / Dorico / Logic。记谱与音轨同源，每个音都来自同一份 `score.json`。长篇组曲的 18 页谱面在 [`out/suite-20261205/sheet/`](out/suite-20261205/sheet/)。

---

## 素材与授权

- 钢琴音源：**Salamander Grand Piano V3**，Alexander Holm 录制，CC-BY 3.0，经 Tone.js CDN 取样（30 个音，A0–C8，就近音重采样）。对外发布请保留片尾署名。
- 字体：Noto Serif Display / Noto Serif CJK SC（SIL OFL）。
- 乐谱、画面、混音均为本项目生成，可自由使用。

## 方法来源

按两个 GitHub 技能的做法实现：

1. [illodev/drawn-by-code](https://github.com/illodev/drawn-by-code) 的 `sound` —— 先定速度与拍点，画面跟着音乐走；音乐自己合成以规避版权；不看波形不下结论；母带压到 −14 LUFS。
2. [changroro/code-video](https://github.com/changroro/code-video) 的 `code-video` —— 每一帧是时间的纯函数 `drawFrame(t)`；Canvas 画帧、无头 Chrome 截帧、ffmpeg 编码；先审静帧再渲全片。

GitHub 拉整仓很慢，实际是读了两个仓库的 `SKILL.md`，按其方法自建管线，没有套用它们的模板代码。
