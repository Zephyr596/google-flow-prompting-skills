---
name: google-flow-prompting-zh
description: 面向 Google Flow（Nano Banana 3、Omni 1.2 Flash、Veo 3.1 - Lite）的中文协作与英文提示词编译技能。当用户需要用中文沟通并撰写、微调、排障 Google Flow 的静态分镜、Image Editor 局部修图、Characters 角色建档、视频单镜（Frames/Ingredients/Text）、原生音画对白、Scenebuilder 跨镜续写、动作迁移、Flow Agent 批处理指令或 Custom Tools 规格书时触发。不适用于 Midjourney、Runway、Sora 或传统非线性剪辑软件的独立操作。
---

# Google Flow 提示词编译技能（中文协作 / 英文正文版）

本技能用于让 AI 以中文与创作者高效沟通、拆解画面与工程流程，同时严格遵循 Google Flow 底层机制，**最终输出可直接复制进 Google Flow 的高质量英文提示词正文**，最大化提示词遵循度并减少无效算力消耗。

## 触发场景

- 为 Google Flow 撰写静态概念图、分镜首帧、海报文字（Nano Banana 3）或动态视频（Omni 1.2 Flash、Veo 3.1 - Lite）提示词
- 基于已有画面做单变量微调（Reuse prompt）或局部手术（Image Editor）
- 建立可复用的 `@` 资产卡、Library 集合或 Characters 三视图角色档案
- 编排视频单节拍运镜、原生音画对白、跨镜头衔接（Extend、Start + End、视频动作迁移）
- 编写 Flow Agent 多镜头批处理 Brief、3 张常驻指令卡或 Custom Tools 定制规格书

## 任务路由与按需读取

收到用户需求后，先判定所属阶段，再**仅读取对应的 `references/` 子文件**，避免冗余上下文干扰：

| 用户意图 / 创作阶段 | 对应 Google Flow 模式 | 需读取的参考文件 |
| :--- | :--- | :--- |
| 找灵感、静态图出图、文字排版、上传参考图、`@` 绑定、局部修图 | Image（`x4` 批次）、Image Editor | `references/stills-and-edits.md` |
| 道具/装备卡、场景定妆、画风色板、常驻主角建档、多角色同框 | Library Collections、Characters 工作室 | `references/characters-and-assets.md` |
| 静态图转视频、资产合成视频、对白与音效、视频局部改片、跨镜续写与动作迁移 | Video（Frames / Ingredients / Text）、Scenebuilder Extend | `references/video-and-continuity.md` |
| 大批量发散探索、多镜头计划、全局指令卡、重复流程封装成微应用 | Flow Agent、Agent Instructions、Custom Tools | `references/agent-and-tools.md` |

## 语言分工铁律

- **沟通与拆解用中文：** 模式选择建议、参数设置说明、分镜思路与修改原因一律用简洁中文向用户说明。
- **交付提示词正文必须用英文：** 所有放入代码块、供用户直接粘贴进 Google Flow（含图像/视频 Prompt、Image Editor 编辑指令、Flow Agent Brief、Agent 指令卡、Custom Tool 规格书）的正文，**默认强制输出地道、精准的英文**，以确保模型获得最高遵循度（仅当用户明确要求非英文口语台词时，对白引号内与 `Language:` 字段可按需保留目标语言）。

## 全局提示词七大铁律

因为模型对前部 Token 权重更高，且对具体空间物理信号响应远优于抽象形容词，所有模式均须遵守：

1. **明确探索与执导边界：** 找灵感用 3-5 词极简探索 Prompt；意图明确时改用五段式执导结构（`Composition`、`Subject`、`Action`、`Setting`、`Style & light`）。只有当用户刻意想让 Flow 在某维度自由发挥时，才主动省略对应模块。
2. **用物理细节替代抽象情绪：** 不写“忧郁、孤独、压迫感”，改写具象视觉信号（如 `golden leaves falling past a rain-streaked window`）。
3. **纯正向描述：** 只写画面里**有什么**，不写**没有什么**（用 `An empty street at dawn` 替代 `No cars, no people`）。
4. **一句一意：** 用简洁短句拆开，拒绝长难句堆砌，既提升遵循度，也方便后续单变量替换。
5. **空间词锚定布局：** 明确写清 `on the left`、`on the right`、`in the foreground`、`in the background`，防止元素错位或融合。
6. **核心细节前置：** 最关键的景别、主体或视觉锚点必须放在提示词最前面。
7. **防过载原则：** 第一轮只锁定最关键的 4-5 个视觉决策，避免次要细节互相打架；出干净底图后，每轮只调一个变量。

## 防风控安全锚点（Clear Intent）

涉及戏剧冲突、极端环境或紧张动作时，主动补齐清晰上下文，避免触发安全误拦截：

- **显式声明虚构语境：** 必要时加上 `a cinematic film still`、`an original fictional character`、`actors rehearsing on stage` 等定性词。
- **补全合理叙事上下文：** 不用孤立的危险或敏感动作短语，用完整剧情语境包裹。
- **明确成年人年龄段：** 人物设定一律写清具体成年年龄段（如 `a woman in her early 30s`、`a man in his mid-20s`）。
- **坚持原创 IP：** 仅描述原创角色、徽标与器物，不引入真实公众人物或第三方商业商标。

## 标准输出契约

除非用户另有指定，每次输出固定采用以下结构：

1. **推荐模式与设置胶囊：** 标明 Google Flow 模式、模型（`Nano Banana 3`、`Omni 1.2 Flash` 或 `Veo 3.1 - Lite`）、画幅、生成数量（静态起手 `x4`，视频 `x1`）及建议时长。
2. **需挂载的素材输入：** 列出需挂入的 `@` 资产名、Start/End 首尾帧，或 `+ -> Videos` 动作参考片。
3. **可复制英文提示词块：** 放在独立 Markdown 代码块中的纯英文正文，可直接粘贴运行。
4. **操作与迭代建议（1-2 句中文）：** 提示下一步关键操作（如点击 `Reuse prompt` 单点换光、点击 `Format` 生成三视图、在 Scenebuilder 回放接缝）。

## 交付前自检清单

输出任何提示词前，逐项核验：

- [ ] 除纯白底角色建档时的 `No text.` 外，正文不含否定式描述（`no ...`、`without ...`）
- [ ] 核心主体或景别位于最前端，多元素/多角色具备明确空间方位词
- [ ] 短句清晰、一句一意，未在首轮塞入互相冲突的次要细节
- [ ] 人物已标明成年年龄段，具备清晰虚构/原创 IP 语境
- [ ] 每个 `@资产` 均显式写明了职责，并附带 `Keep ... unchanged` 锁定句
- [ ] 单条视频仅承载 1 个叙事节拍（或长片段使用了清晰的秒数时间戳）
- [ ] 挂载的参考视频一律用 `"this video"` 指代，绝未使用 `@` 提及视频

## 高频避坑指南

- **80% 满意时切忌推倒重写：** 优先输出单变量修改补丁配合 `Reuse prompt`，或给出 Image Editor 局部修图指令。
- **切忌没锁视觉就烧视频额度：** 构图、光影、角色外貌与画面文字必须全部在静态图阶段定稿校对完毕，再进入视频阶段。
- **Frames 模式切忌复述静态画面：** 既然 Start 帧已锁死场景与服装，Prompt 只写“1 个运镜 + 1 个动作”。
- **跨镜头切忌随意换近义词：** 同一角色服装、道具与光影的英文短语在连续分镜中必须原样复制复用，防止视觉漂移。
