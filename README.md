# video-prompt-craft

AI 视频提示词工具集,覆盖文生视频、图生视频、多镜头分镜,适配 Sora、Runway、Kling(可灵)、Seedance、Vidu、Pika、Wan 等主流平台。

三个协同的 Claude Skill,参考 [novel-writing-skill](https://github.com/wanna-money/novel-writing-skill) 的多技能架构,把六本影视经典(《救猫咪》《故事》《电影剧本写作基础》《分镜头脚本设计教程》《影视分镜头设计与应用》《以眼说话》)的编剧、分镜、视觉理论,全部转化为**服务 AI 视频提示词生成**的可操作方法论。

> **核心理念**:你不是在描述整个世界,而是在描述**镜头里的一格**。而 AI 模型不会替你讲故事——每个镜头都是一张独立的施工图。

## 三个 Skill

| Skill | 职责 | 触发词示例 |
|------|------|-----------|
| `video-storyboard` | 想法 → 有叙事张力的分镜脚本:立意定调→叙事结构→场景设计(±/冲突)→镜头语言→视觉强度→分镜定稿 | "帮我把这个创意做成分镜"、"这段故事怎么拍成短视频"、"设计一个30秒广告的镜头" |
| `video-prompt` | 分镜 → 平台提示词:通用公式 + Seedance 2.0 语法 + 各平台适配 + 迭代优化 | "写一个Seedance提示词"、"把这个镜头翻译成Sora提示词"、"图生视频提示词怎么写" |
| `video-review` | 分镜/提示词多视角审查:结构/镜头语言/视觉/一致性四视角,S1–S4 分级报告 + 失败模式诊断 | "审查一下这份分镜"、"帮我看看这组提示词有没有问题" |

典型协作顺序:`video-storyboard` 出分镜表 → `video-prompt` 逐镜渲染提示词 → `video-review` 审查 → 按报告返回对应 skill 修改。三者也可独立触发(只写单个提示词直接用 `video-prompt`)。

## 共享子 Agent

`agents/` 目录下三个子 agent,随插件安装自动注册(Claude Code 会话启动时加载为 `subagent_type`),被三个 skill 共享调用:

- **storyboard-director**:分镜结构设计(叙事/镜头语言/视觉),被 `video-storyboard` 委派,也承担 `video-review` 的结构+镜头语言视角。
- **prompt-engineer**:逐镜提示词渲染(平台语法),被 `video-prompt` 委派。
- **shot-critic**:只读审查(单视角对抗式),`video-review` 的四视角唯一使用方。

任一 agent 不可用时,各 skill 自动降级为主线程直接执行,不阻塞流程。

## 功能亮点

- **节拍时间表(长度无关)**:15节拍/三幕结构的内部比例不变,可等比缩放到 15s/30s/60s,直接算出"第几秒该出什么"。
- **场景之戏可判定化**:每个镜头必填 `+/-`(情绪极性翻转)与 `><`(一个冲突),填不出就删——把"这镜有没有戏"变成客观问题。
- **完整镜头语言速查**:景别/角度/运镜/转场中英对照 + 轴线180°、安全镜头、情绪→镜头对照表。
- **视觉强度曲线**:对比与相似作为总原则,视觉张力叠在故事张力之下同步起伏。
- **Seedance 2.0 全语法**:主体定义、@参考、编辑/延长、文字生成、音效符号。
- **失败模式症状库**:ID漂移/分身/风格漂移/跳轴/延长跳变等,每种给根因+修法。

## 文件结构

```
video-prompt-craft-skill/
├── .claude-plugin/
│   └── plugin.json                 # 插件元数据
├── agents/                         # 共享子 agent(插件根目录,自动注册)
│   ├── storyboard-director.md
│   ├── prompt-engineer.md
│   └── shot-critic.md
├── README.md
└── skills/
    ├── video-storyboard/
    │   ├── SKILL.md                # 六阶段分镜方法论
    │   ├── references/             # story-structure / shot-language /
    │   │                           # visual-aesthetics / storyboard-workflow
    │   └── assets/                 # storyboard-template / beat-sheet-template
    ├── video-prompt/
    │   ├── SKILL.md                # 通用公式 + Seedance 2.0 语法 + 平台适配
    │   ├── references/             # aesthetics / examples / prompt-optimization
    │   └── assets/                 # prompt-template
    └── video-review/
        ├── SKILL.md                # 四视角审查 + S1–S4 分级
        └── references/             # review-checklist / failure-modes
```

## 安装

### Claude Code(作为插件)

```bash
# 用户级
cp -R video-prompt-craft-skill ~/.claude/plugins/
# 或开发时软链接
ln -s "$(pwd)/video-prompt-craft-skill" ~/.claude/plugins/video-prompt-craft
```

安装后三个 skill 与三个共享 agent 自动注册。也可只把单个 skill 目录复制到 `~/.claude/skills/`:

```bash
cp -R skills/video-prompt ~/.claude/skills/       # 只要提示词层
cp -R skills/video-storyboard ~/.claude/skills/    # 只要分镜方法论
```

### 其他平台

```bash
# 通用 AgentSkills.io 兼容客户端:把 skills/ 下各目录复制到对应 skills 目录
cp -R skills/* ~/.agents/skills/
```

## 使用

当你提出分镜、提示词或审查相关的请求时,对应 skill 会自动触发:

- "把'一个孤独的宇航员在废弃空间站发现一株植物'做成30秒分镜"(video-storyboard)
- "给这个镜头写 Seedance 2.0 提示词,要参考图片1的人物"(video-prompt)
- "审查一下这份分镜表,重点看跳轴和一致性"(video-review)

## 支持的生成模式(video-prompt)

| 模式 | 输入 | 提示词重点 |
|------|------|-----------|
| 文生视频 T2V | 纯文本 | 完整视觉描述 |
| 图生视频 I2V | 图 + 文 | 只写动作 + 运镜 |
| 首尾帧 | 2图 + 文 | 过渡动作 |
| 多镜头/分镜 | 文本 | 镜头1/2/3 标签 |
| 多模态参考 | 图/视频/音频 + 文 | 主体锚定 + @参考语法 |
| 视频编辑 | 视频 + 文 | 增/删/改元素 |
| 视频延长 | 视频 + 文 | 向前/向后/轨道补全 |
| 声音同步 | 文本 | 视觉 + 显式声音描述 |

## License

MIT
