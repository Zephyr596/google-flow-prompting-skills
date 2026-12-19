# 视频生成、原生音画与跨镜头衔接规范

当任务涉及动态镜头生成、原生对白与音效、视频局部编辑，或多镜头连续叙事时，遵循本参考规范（最终交付给 Google Flow 的 Prompt 块一律使用英文）。

## 1. 视频起手模式路由矩阵

| 起手模式 | 触发方式 | 最适用场景 | 核心约束 |
| :--- | :--- | :--- | :--- |
| **Frames -> video** | 悬停成品静态图点 `Animate`（自动入 Start 槽）或 `Video -> Frames` | 构图、服装与光影已在静态图阶段锁死 | **只写运动**（1 个运镜 + 1 个动作）。Pro/Ultra 跑 Omni 1.2 Flash（720p），免费版跑 Veo 3.1 - Lite（720p）；界面隐藏 `+` 与 Agent。 |
| **References -> video（Ingredients）** | 默认 Video 框直接 `+` 或 `@` 挂入多个资产 | 未提前合成首帧，需要直接将 `@角色` 与 `@道具` 组合进动态镜头 | 自动运行 Omni 1.2 Flash。需完整写明场景、光影、动作、运镜与声音。 |
| **Text -> video** | 默认 Video 框纯文字输入 | 开放动态探索，或从零生成纯对白镜头 | 遵循五段式结构 + 电影镜头语言 + 音画区块。 |

*快捷方式：* 不想手动切模式时，可直接向 Flow Agent 描述意图，由其自动路由对应视频模式。

## 2. 运镜、动作节拍与时长编排

- **Frames 模式“只写运动”铁律：** Start 帧已锁定服装与场景，切勿重复描写静态背景（除非某细节对动作不可或缺）。示例：`Slow orbit around the dancer as desert wind billows the pleated vermilion coat outward. One continuous move.` 若节奏不对，点 `Reuse prompt` 仅修改运动词。
- **电影镜头语言：** 显式组合 **景别**（`Wide`、`Medium`、`Close-up`）与 **运镜**（`Static`、`Pan`、`Tilt`、`Push-in`、`Pull-out`、`Tracking`、`Crane`、`Handheld`、`Aerial`、`Low angle`、`Rack focus`）。
- **单镜单节拍（One beat per clip）：** 严禁在单条短片中塞入 3-4 个连续动作（易致画面跳变、畸变与手部穿模）。每条片段只留足空间完成一个清晰动作，手部交互尽量简洁，下一步切新镜头或用 Extend 续写。
- **长片段时间戳控节奏：** Omni 1.2 Flash 支持 `3s-10s`（免费版）及最高 `15s`（Plus/Pro/Ultra）。可用清晰秒数锚点编排节奏：`At the 2-second mark, a tiny garden snail glides into frame; at the 5-second mark, she notices it and smiles.`

## 3. 原生音画与对白标准格式

Omni 1.2 Flash 与 Veo 3.1 - Lite 均原生支持环境音、音效与人声对白。多人对白需保持简短，并在每句引号台词旁紧绑说话人的视觉特征与站位，防止串音：

```text
[Shot size, setting, lighting, and camera move.]

[Speaker A, visual/position cue and voice tone]: "Exact short line." [Speaker B, visual/position cue and voice tone]: "Exact short reply."

Sound: [concrete sound effects, ambient layer, optional music]. Language: [English / target language].
```

## 4. 视频局部改片与导出规格

- **单点视频编辑：** 可通过 `+` 上传外部视频（免费版 <=10s / 付费版 <=15s，超长自动唤起裁剪器），或在桌面端点击任意已生成视频，在 `Describe how to edit this video` 栏输入单一目标改动：

```text
In this clip, change the satin jacket to metallic silver. Keep everything else the same.
```

- **挂载参考修片：** 使用 Omni 1.2 Flash 时，可在视频编辑栏点击 `+` 引入参考图或 `@角色` 资产（或在 Agent 模式 / `Video -> Ingredients` 中拖入视频并说明修改）。
- **导出与超分：** 通过网格或 Scenebuilder 内的 `Download` 导出，支持 `720p Original`、`1080p Upscaled`、`4K Upscaled` 或 `270p Animated GIF`。

## 5. 跨镜头衔接三大引擎

| 衔接模式 | 输入要素 | 连续性机制 | 最佳适用场景 |
| :--- | :--- | :--- | :--- |
| **01. Extend（Scenebuilder）** | 现有 `3s-30s` 片段 + 续写时长 `3s-10s`（默认 `4s`，Omni 1.2 Flash） | 读取原片尾段，无缝延续运镜速度、主体动势与光影 | 拉长单个情绪或动作节拍 |
| **02. Start + End 首尾帧** | `Video -> Frames` 的 `Start` 和 `End` 槽各放一张静态图（`⇄` 可互换） | **无历史动势数据**（即使 Start 帧截自上一段视频），仅严格做首尾两帧之间的插值过渡 | 刻意设计的转场，或必须精准落位到特定终点的镜头 |
| **03. Video -> Ingredients（`@Refs`）** | `@角色` / `@道具`（+ 可选 `+ -> Videos` 动作参考视频） | 不依赖共享帧，跨全新机位/场景锁定身份与动作轨迹 | 正反打切机位、多视角覆盖、精准复刻真实运动 |

### 各模式关键语法与避坑

- **Extend 规则：** 桌面端在 Scenebuilder 打开片段 -> 点击时间轴末端 `+` -> 选择 `Extend`。Prompt **只写基于当前画面的合理物理延续**，严禁凭空冒出新物体。生成后务必跨接缝回放；若跳帧或漂移，撤回、简化动作并在续写时通过 `+` 重新挂载 `@角色` 参考。
- **Start + End 规则：** 清晰描述从首帧构图到尾帧构图的镜头运动路径（如 `Smooth camera push-in from the exterior window into an interior close-up of the face.`）。
- **视频动作迁移（`+ -> Videos`）核心语法红线：** 挂入短动作参考片（免费 <=10s / 付费 <=15s，输出时长锁定为 `Length based on ingredient`）。**视频资产不能用 `@` 提及**，在英文 Prompt 中必须一律用 **`"this video"`** 指代：

```text
Replace the walker in this video with @Otis and transform the setting into rain-slicked dusk cobblestones past warm amber-lit bookshop windows, keeping the exact brisk walking pace and low-angle tracking camera. Subtle footsteps and rain ambience.
```

## 6. 保持多镜头像同一部作品的 4 个习惯

1. **锁死时间与布光：** 同一场戏的连续镜头保持完全一致的时间、天气与主光源方向。
2. **原样复用英文锚点短语：** 跨镜头描写同一服装、道具与环境时，直接复制粘贴相同英文词组，不要换近义词。
3. **全程携带 `@` 资产：** 切镜后持续挂载相同的 `@角色`、`@道具` 与画风色板。
4. **用 `Save frame` 沉淀新素材：** 在视频预览中暂停于理想瞬间，点右下角 `Save frame` 存回网格，直接用作下一镜 Start 帧或新的光影/场景参考。
