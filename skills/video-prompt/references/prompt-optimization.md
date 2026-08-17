# Prompt Optimization Strategies

Advanced techniques for improving video generation prompt quality, including platform-specific troubleshooting for Seedance 2.0.

---

## Method 1: Iterative Refinement

The single most effective technique for reliable video generation:

1. **Change only one variable at a time** — if you change both the camera movement and the lighting, you won't know which caused the improvement or regression.
2. **Start with 5–10 second clips** — validate style and composition before committing to longer durations.
3. **Start at 720p/1080p** — upgrade to 4K only after composition is confirmed.
4. **Use seed locking** (if available) — generate multiple takes with the same seed to compare prompt variations fairly.

---

## Method 2: LLM-Assisted Expansion

Use a large language model to expand a rough idea into a structured prompt:

### System Prompt Template

```
You are a video prompt engineer. Given a rough idea, expand it into a structured prompt following this formula:

[Subject description] + [Scene/Environment] + [Primary action] + [Shot type] + [Camera movement] + [Lighting/Style] + [Quality] + [Constraint tags]

Rules:
- Be concrete and visual, never abstract
- One primary action per shot
- Always specify camera shot type and movement
- Always specify lighting
- Keep under 200 words
- Add constraint tags: no subtitles, no watermark
- Output both Chinese and English versions
```

### User Input Example

```
小猫在雪地里玩雪球
```

### Expected LLM Output

```
一只橘色小猫蹲在铺满白雪的花园里，用前爪拍打一个小雪球，雪球滚动后碎裂，雪花碎屑飞溅到小猫的脸上，它眯眼甩头。
中景，镜头从侧面缓慢推近到近景，柔和的阴天漫射光，写实风格，浅景深，暖色调，1080P。保持无字幕。
```

---

## Method 3: Platform Prompt Enhancement

Many platforms offer a `prompt_extend` or `enhance` feature:

- **When to use**: Your prompt is short and broad (under 30 words)
- **When NOT to use**: You need precise control over specific details
- **How it works**: The platform's AI rewrites your prompt with added detail

If the expanded prompt deviates from your intent, disable this feature and write a detailed prompt manually.

---

## Method 4: Negative Prompting

Some platforms support negative prompts. Common patterns:

```
Negative: blurry, low quality, deformed hands, extra fingers, watermark, text overlay,
overexposed, underexposed, motion blur, duplicate frames, inconsistent lighting
```

For Seedance 2.0, use **inline constraint tags** instead (more reliable than a separate negative prompt field).

---

## Method 5: Decomposition for Complex Scenes

When a scene is too complex for a single generation:

1. **Break into shots**: Convert a complex scene into a multi-shot storyboard
2. **Generate individually**: Create each shot separately
3. **Edit together**: Use video editing software to combine
4. **Maintain consistency**: Keep style, lighting, and color tone keywords identical across all shots

### Example Decomposition

**Complex idea**: "A chase scene through a market"

| Shot | Description |
|------|-------------|
| Shot 1 | Wide establishing shot of busy market, warm afternoon light |
| Shot 2 | Close-up of runner's feet hitting wet cobblestones, low angle |
| Shot 3 | POV shot weaving through market stalls, handheld camera |
| Shot 4 | Medium shot of pursuer knocking over a fruit stand |
| Shot 5 | Wide shot from above as runner disappears into an alley |

Each shot generated with consistent `warm afternoon light, cinematic, slightly desaturated` tags.

---

## Prompt Length Guidelines

| Scenario | Recommended Length |
|----------|-------------------|
| Simple subject + action | 30–50 words |
| Standard scene | 50–100 words |
| Detailed cinematic shot | 100–200 words |
| Multi-shot storyboard | 50–100 words per shot |
| Maximum effective length | ~300 words per shot |

Beyond 300 words per shot, most models begin to ignore later elements.

---

## Common Anti-Patterns

| Anti-Pattern | Why It Fails | Fix |
|--------------|-------------|-----|
| "A beautiful scene of..." | Abstract, non-visual | Describe what makes it beautiful specifically |
| "Amazing, stunning, incredible" | Superlatives add no visual info | Replace with concrete visual details |
| Multiple complex actions | Model picks one or fails | One primary action per shot |
| Contradictory instructions | "bright dark moody cheerful" | Pick one lighting/mood direction |
| Copy-pasting long passages | Models lose focus | Distill to key visual elements |
| No camera specification | Model chooses randomly | Always specify shot type + movement |
| No constraint tags | Subtitles/watermarks appear | Always add 保持无字幕, 不要生成水印 |
| Forcing precise timestamps | Seedance timing is unstable | Use 镜头1/2/3 labels instead |
| `参考<视频N>` in edit tasks | Model treats it as reference only | Use `<视频N>` directly for edit/extend |

---

## Seedance 2.0 — Known Issues & Fixes

### ID Drift / Face Swap (人物ID漂移)

**Symptom**: Character changes appearance mid-video or resembles a celebrity (triggers content moderation).

**Root causes**:
- Face reference mixed with full-body pose/clothing reference in one image
- Face occupies too small a portion of the reference image

**Fix**:
1. Prepare a **separate headshot** (大头照) — head only, neutral expression, minimal background
2. Define the subject clearly: `<主体1>的面部特征参考图片1（大头照），妆造参考图片2（全身照）`
3. Put the most important reference **first** in the prompt
4. Do NOT use multi-view / three-view photos — the model may interpret them as multiple different characters

---

### Duplicate Characters / Twin Problem (双胞胎问题)

**Symptom**: Two identical-looking characters appear in the same frame.

**Root causes**:
- Character definitions in prompt are ambiguous
- Three-view / multi-view reference images used

**Fix**:
1. **Name each character** with clear reference: `张三（对应图片1）`、`李四（对应图片2）`
2. **Add global constraint**: 
   ```
   视频全程禁止出现外形、着装、配饰完全一致的人物，禁止生成同款分身、双胞胎效果，同一画面中仅保留单个对应人物，不出现人物重复复刻
   ```
3. Use single-person photos as references, not multi-view sets
4. Keep the prompt concise — excessive text causes model confusion

---

### Style Drift to Realism (风格漂移)

**Symptom**: Wanted 2D anime / 3D cartoon but output looks realistic.

**Root cause**: Style not explicitly stated; model defaults to its most-trained style (photorealism).

**Fix**:
- Explicitly add the style tag: `2D日漫风格` / `3D国风漫画` / `吉卜力手绘风格`
- If precision is critical: convert your reference image to the target style first, then use it as input

---

### Unwanted Subtitles

**Symptom**: Subtitles appear in video without being requested.

**Fix**:
- Add constraint tag: `保持无字幕` or `避免生成任何文字或字幕`
- If reference assets contain text, remove text from assets first (use image/video editing)
- Prefer **landscape (横屏)** format — subtitle occurrence rate is significantly lower than portrait (竖屏)
- Note: 100% prevention is not guaranteed; these measures reduce probability

---

### Unwanted Logo / Watermark

**Symptom**: Another platform's logo or watermark appears.

**Fix**: Add `不要生成水印` / `不要生成Logo` to the prompt.

---

### Video Extension — Seam Artifacts (延长视频衔接处跳变)

**Symptom**: Sudden jump, flash, or content revert at the splice point when concatenating extended clips.

**Fix** (post-processing in CapCut / Premiere / DaVinci):
1. At each splice point: **trim last 6 frames** of the preceding clip
2. **Trim first 1 frame** of the following clip
3. Repeat for all splice points
4. Export and verify smoothness

**Prevention**: End each segment at a **scene cut moment** (转场切镜); begin the next segment from after the cut — this naturally hides the seam.

---

### Video Extension — Quality Degradation (延长画质劣化)

**Symptom**: Each extension cycle degrades image quality; faces develop color patches.

**Fix**:
1. Convert the source video to a **white model (白模) video** first, then extend:
   ```
   将视频转为白色3D模型，人物统一为纯白3D模型，无色彩、无纹理、无阴影，纯白背景，结构稳定、运动流畅。
   ```
2. Prefer **high-resolution images** as reference assets over generated videos
3. **Limit extension cycles** — avoid chaining more than 2–3 extensions

---

### Effects Not Matching Expectation

**Symptom**: Requested a specific visual effect (e.g., countdown animation) but output is wrong.

**Root cause**: Complex effect logic is hard to convey through text alone.

**Fix**: Upload a **reference video** that shows the exact effect. Use:
```
数字"2999"出场方式参考视频1
```

---

### Too Many Reference Characters (参考人物过多)

**Symptom**: Video has wrong number of characters, or characters appear duplicated, when using 5+ character references.

**Limit**: Model stability drops when referencing more than 4 characters.

**Fix**:
1. Split characters into groups of ≤4
2. Generate **group images** first (e.g., 6 characters → 2 images of 3 each)
3. Use the group images as I2V input for the final video

---

### End-of-Video Audio Noise (视频结尾噪音)

**Symptom**: Abrupt click or cut-off noise at video end when narration is included.

**Fix** (CapCut):
1. Import video, select audio track
2. Apply **volume envelope** (音量包络线)
3. Near the end, drag the final keypoint down to 0 — creates a fade-out ramp
4. Preview and confirm the fade

---

### Incorrect Chinese Pronunciation (中文发音不准)

**Symptom**: Rare characters (生僻字) or homophones are mispronounced.

**Fix**: Replace the rare character with a **common phonetically-identical character**:
- Example: "螭龙山" → "吃龙山" (same pronunciation, common character)

Note: This is a workaround, not a complete fix — some edge cases persist.

---

### Mismatched Voice Timbre (音色参考不准)

**Symptom**: Generated voice doesn't match the reference audio timbre.

**Fix**:
1. Add detailed timbre description to the prompt:
   ```
   使用@音频1低厚温润带细碎颗粒感中年男声的音色说...
   ```
2. Keep the dialogue style/tone **consistent** with the reference audio's speaking style
3. Match emotional register between the script and the reference audio

---

## Video Strategy Guide

### When to use Video Extension (连续长镜头)

Best for:
- Single-location dialogue scenes
- Emotional progression (one character's arc)
- Continuous camera movement through a space (一镜到底)

### When to use Segment + Edit (分段拼接)

Best for:
- Scene changes / location cuts
- Action sequences, chase scenes, fight choreography
- Montage / rapid cutting
- Any situation requiring precise timing control

### Hybrid Approach

Combine both methods: use extension for connected dialogue runs, then splice in cutaway shots or transitions separately. This maximizes immersion while maintaining narrative control.

---

## Asset Configuration Best Practices

| Scenario | Recommended Assets |
|----------|-------------------|
| Character-focused (single) | 1 headshot + 1 full body |
| Character-focused (multi) | 1 headshot per character (max 4), group images if 5+ |
| Product showcase | 2–3 multi-angle product images |
| Style + character | 1 character image + 1 style reference image |
| Full production | 1–2 character + 1 scene + 1 camera reference video + 1 audio |

**Rule**: Stay at 4–5 assets maximum. More is not better — excess assets dilute feature priorities and cause conflicts.
