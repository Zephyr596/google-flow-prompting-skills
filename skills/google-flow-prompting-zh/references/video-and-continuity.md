# 视频生成、原生音画与跨镜头衔接规范

## 1. 先按输入选模式，再检查可行性

| 输入与目的 | 模式 | 提示词重点 |
| --- | --- | --- |
| 只有文本 | Text → video | 直接写场景、动作、运镜与声音，无需先生成静帧。 |
| 已有首帧，可选尾帧 | Frames → video | 放入 Start / End，描述运动或首尾画面之间的过渡。 |
| 分别提供角色、产品或风格参考 | Ingredients → video | 明确每项素材的职责，描述环境、光影、动作、运镜与声音。 |
| 已有视频 | 视频编辑、动作参考或 Extend | 分清改原片、借用动作和延长原片，不把视频输入等同于图片素材。 |

**下表是能力参考，不是自动分配规则。** 涉及边界时核对[官方能力表](https://support.google.com/flow/answer/16352836?hl=en)与当前模式、模型、时长、平台及套餐。不根据模式或套餐猜测当前模型。

| 模型 | Text / Frames | Ingredients | 视频编辑 | Extend |
| --- | --- | --- | --- | --- |
| Omni Flash 1.2 | 无订阅 3–10s；Plus/Pro/Ultra 3–15s。Frames 仅限网页端。 | 时长同左 | 时长同左 | 仅网页端 Plus/Pro/Ultra；续写 3–10s，最多 3 张图片参考 |
| Veo 3.1 Lite | 4s、6s 或 8s；支持首帧或首尾帧 | 仅 8s | 不支持 | 不支持 |

例如，无订阅用户在网页端可选 Omni 做 5 秒首帧视频。用户要求 Veo Ingredients 生成 6 秒时，说明可保留 Veo 改为 8 秒，或在可用时保留 6 秒改用 Omni。不擅自取整、切换模型或丢弃参考素材。

**低成本试动作：** 各套餐及无订阅用户均可考虑用 Omni 360p 生成或编辑草稿。同等条件下，官方标示的消耗为 720p 的三分之一，执行前核对界面报价。动作满意后，按可用选项，Plus/Pro/Ultra 可超分至 1080p，Ultra 可至 4K。没有超分权限时，按需另行核价并以更高分辨率重生成，动作可能不同。

## 2. 运镜与节奏

- **Frames：** 优先一个运镜配一个动作。仅在解释运动、保持连续性或用户指定修改时提及相关静态细节。示例：`Slow orbit around the dancer as desert wind billows the pleated vermilion coat outward. One continuous move.` 节奏不理想时，复用原提示词，优先调整运动词。
- **镜头：** 将景别（全景、中景、近景）与运镜（固定、摇摄、俯仰、推近、跟拍）搭配，按需补充角度或焦点变化。
- **节拍：** 短片优先一个清晰动作，简化手与物品的交互。长片可在所选时长内标注时间，例如 `At 2 seconds, a snail glides into frame. At 5 seconds, she notices it and smiles.`

## 3. 原生音画与对白标准格式

新写对白尽量简短，用户指定的台词原样保留，在每句旁标明说话人、站位和语气。区分台词和声线参考：[引用指定声线](https://support.google.com/flow/answer/16353334?hl=en)使用 Omni Ingredients，不用于 Text 或 Frames。

```text
[Shot size, setting, lighting, and camera move.]

[Speaker A, visual/position cue and voice tone]: "Exact short line." [Speaker B, visual/position cue and voice tone]: "Exact short reply."

Sound: [concrete sound effects, ambient layer, optional music]. Language: [English / target language].
```

## 4. 视频局部改片与导出规格

- **局部改片：** 在支持编辑的模式下选取或上传视频，核对允许的时长，获得用户同意再裁剪。指明修改目标和需要保留的属性：

```text
In this clip, change the satin jacket to metallic silver. Preserve the cut of the jacket, the walking pace and the background.
```

- **参考改片：** 用当前可用的选择器挂载图片或角色，说明借用哪些特征、保留哪些属性。
- **下载：** 按当前导出选项区分原生输出与超分，推荐分辨率前核对套餐与消耗。

## 5. 续拍与转场

- **[Extend](https://support.google.com/flow/answer/16935718?hl=en)：** 有权限时选中视频并选择 Extend，描述现有动作如何延续。跨接缝回放检查速度、身份与光线，跳变时简化动作或按可用选项增加图片参考。
- **没有 Extend 权限或入口：** 暂停在最后一个可用画面，点 `Save frame`，将尾帧放进下一段 Frames 的 Start 槽。静态图不能继承运镜惯性。重新写明运动方向、速度与主体动作，再检查接缝。示例：`Continue tracking right at walking speed as the cyclist pedals past the gate.`
- **Start + End：** 需要明确的落点构图时放入首尾两帧，描述连接两个画面的相机路径与动作，不只描述终点。
- **更换机位或场景：** 用 Ingredients 延续主体身份，不必共享首帧。
- **动作迁移：** 通过当前视频选择器挂载或拖入片段，核对时长和输出是否跟随原片。Flow Academy 示例中的 `this video` 适合指代一条已挂载视频，不是强制语法。界面支持时可选实际 `@` 标识；多条视频用真实名称或职责区分。

```text
Replace the walker in this video with @Otis and transform the setting into rain-slicked dusk cobblestones past warm amber-lit bookshop windows, keeping the exact brisk walking pace and low-angle tracking camera. Subtle footsteps and rain ambience.
```

## 6. 保持多镜头像同一部作品的 4 个习惯

1. 同一场景尽量延续时间、天气与主光方向，除非镜头设计要求变化。
2. 未改变的服装、道具与环境使用相同描述词。
3. 所选模式支持时，继续挂载相关角色与风格参考。
4. 保存有用的画面作为下一镜首帧或视觉参考。
