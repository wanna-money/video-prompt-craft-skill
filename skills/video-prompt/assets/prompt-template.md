# Video Prompt Templates

Fill-in-the-blank templates for every generation mode.

---

## Quick Template (Universal)

```
[WHO/WHAT: subject with specific visual details]
[WHERE: environment/scene description]
[ACTION: one primary motion or event]
[CAMERA: shot type + camera movement]
[LOOK: lighting + style + color tone]
[QUALITY: resolution]
[CONSTRAINTS: 保持无字幕 / 不要生成水印]
```

---

## Full Template (Chinese)

```
## 模式: [文生视频 / 图生视频 / 首尾帧 / 多镜头 / 多模态参考 / 视频编辑 / 延长视频 / 声音同步]
## 平台: [通用 / Sora / Runway / Kling / Seedance 2.0 / Wan / 其他]
## 画面比例: [21:9 / 16:9 / 4:3 / 1:1 / 3:4 / 9:16]
## 时长: [5秒 / 8秒 / 10秒 / 15秒]
## 分辨率: [480p / 720p / 1080p / 4K]

### 提示词

[主体描述：外貌、服装、特征]，
[场景环境：地点、天气、时间、氛围]，
[主要动作：一个清晰的动作描述]。
[景别：特写/中景/全景等]，[运镜：推进/拉远/环绕/固定等]，
[光线：光源类型+光线质感]，[风格：电影/写实/动漫等]，[色调：暖/冷/特定色彩]，
[画质参数]。
[约束词：保持无字幕，不要生成水印]
```

---

## Full Template (English)

```
## Mode: [T2V / I2V / First+Last Frame / Multi-shot / Multimodal-Reference / Video-Edit / Video-Extension / Sound-synced]
## Platform: [Any / Sora / Runway / Kling / Seedance 2.0 / Wan / Other]
## Aspect ratio: [21:9 / 16:9 / 4:3 / 1:1 / 3:4 / 9:16]
## Duration: [5s / 8s / 10s / 15s]
## Resolution: [480p / 720p / 1080p / 4K]

### Prompt

[Subject: appearance, clothing, features],
[Scene: location, weather, time of day, atmosphere],
[Action: one clear primary action].
[Shot type: close-up / medium / wide / etc.], [Camera: push in / pull back / orbit / static / etc.],
[Lighting: source + quality], [Style: cinematic / photorealistic / anime / etc.], [Color: warm / cool / specific palette],
[Quality tags].
[Constraints: No subtitles. No watermark.]
```

---

## I2V Template

```
[动作描述：主体如何运动（手、腿、头、肩等部位 + 幅度/速度）]，
[环境动态：风/水/光线变化等自然动态]。
[运镜：镜头如何移动，或"固定镜头，无运镜"]。
（不要描述主体外貌和场景——图片已包含）
保持无字幕。
```

---

## First + Last Frame Template

```
[过渡动作：从首帧到尾帧之间发生了什么]。
[运镜：如何拍摄这段过渡]。
[风格/光线]，高清。保持无字幕。
```

---

## Multi-Shot Template (镜头1/2/3)

```
[整体叙事概述：一句话描述整段视频的故事/氛围]

镜头1：[景别+运镜]，[场景]，[主体动作/表情]，[位置/空间]，[音频信息（可选）]。
镜头2：[景别+运镜]，[场景]，[主体动作/表情]，[位置/空间]，[音频信息（可选）]。
镜头3：[景别+运镜]，[场景]，[主体动作/表情]，[位置/空间]，[音频信息（可选）]。

[全局画质风格]。保持无字幕，不要生成水印。
```

> Note: Do NOT use precise timestamps (0–3s) for Seedance 2.0 — the model's timing support is unstable. Let it pace naturally.

---

## Sound-Synced Template

```
[标准视觉提示词]

（[背景音乐：风格 + 氛围]）
<[音效：音源 + 行为 + 环境音]>
[台词使用 {内容} 格式，或写"无台词"]
保持无字幕。
```

**Symbol reference:**
| Content | Symbol | Example |
|---------|--------|---------|
| 背景音乐 | （） | （轻柔的钢琴曲，节奏舒缓）|
| 音效 | <> | <远处传来狗叫声> |
| 台词 | {} | {你好，世界} |
| 字幕文本 | 【】 | 【第一章：启程】|

---

## Seedance 2.0 — Multimodal Reference Template

```
## 素材配置
图片1：[角色大头照]
图片2：[角色全身照 或 场景参考图]
视频1：[运镜参考视频（可选）]
音频1：[BGM 或 音色参考（可选）]

## 主体定义（多角色时使用）
将图片1中[2-3个特征]的人物定义为[角色名]
将图片2中[2-3个特征]的人物定义为[角色名]

## 提示词
参考[图片/视频/音频N]的[参考维度]，生成...

镜头1：[运镜]，[场景]，[角色名]@图片N [动作/表情]，[空间关系]。[音频描述]
镜头2：[运镜]，[场景]，[角色名]@图片N [动作/表情]，[空间关系]。[音频描述]
镜头3：[运镜]，[场景]，[角色名]@图片N [动作/表情]，[空间关系]。[音频描述]

[全局画质风格约束]。人物面部稳定不变形，动作自然流畅。
保持无字幕，不要生成水印。
```

---

## Seedance 2.0 — Video Edit Template

```
## 待编辑视频
视频1：[描述原视频内容]

## 编辑指令（选择适用类型）

### 增加元素
在视频1的[位置]添加[元素特征]，[出现时机]，[与原内容的关系]。

### 删除元素
清除视频1中的[需删除元素]，保持[保持不变的部分]。

### 修改元素
严格编辑视频1，将其中的[原特征]修改为[新特征]，运镜/其他元素不变。

[保留部分的约束：保持原有光线风格/运镜/背景等]
不要生成水印。
```

> ⚠️ Never use `参考视频N` for edit tasks — write `视频N` directly.

---

## Seedance 2.0 — Video Extension Template

```
## 延长方式（选择一种）

### 单向延长
向后延长视频1，[目标总时长]秒视频，[接续内容描述]。
（[背景音乐描述]）[画质风格约束]。

### 向前延长
向前延长视频1，[目标延长时长]秒，[前导内容描述]。

### 轨道补全（多片段串联）
视频1 + [过渡描述] + 接视频2 + [过渡描述] + 接视频3。
全程保持镜头语言连贯，画面风格统一。
```

> ⚠️ Never use `参考视频N` for extension tasks — write `视频N` directly.
> For seam artifacts: trim last 6 frames of prior clip + first 1 frame of next clip in post.

---

## Seedance 2.0 — Text in Video Template

```
### 广告语（Slogan）
[视觉场景描述]，后画面[变化方式]，画面[位置]以[字体风格]显示文字【广告语内容】，[文字特征：颜色/风格]。

### 字幕
[视觉场景描述]。
[角色]说：{台词内容}。画面底部出现字幕，字幕内容为「台词内容」，字幕与音频节奏完全同步。

### 气泡台词
[场景]，[角色]说{台词内容}，角色周围出现气泡，气泡里写着台词。
```

---

## Constraint Tags Reference

Add these at the end of any prompt to reduce artifacts:

```
保持无字幕                          → prevents auto-generated subtitles
避免生成任何文字或字幕              → stronger subtitle prevention
不要生成水印                        → prevents watermarks
不要生成Logo                        → prevents logo generation
人物面部稳定不变形，动作自然流畅    → prevents face deformation
全程保持人物外形一致                → prevents ID drift
视频全程禁止出现外形、着装、配饰完全一致的人物，禁止生成同款分身
                                    → prevents twin/duplicate character problem
```
