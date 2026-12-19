# 可复用资产与 Characters 角色建档规范

用于静态图与视频之间复用产品、场景、画风或角色。

## 1. 非角色可复用资产与集合归档

对于不需要绑定声线和行为记忆的道具、徽标、场景与色板，在网格保留干净单图或参考表，通过 `Rename` 命名以便 `@` 调用，并在 `Library -> + Create collection` 归档为成套项目资产包：

- **Product card（产品/道具卡）：** 1-3 个角度的干净图，表面编号或标签清晰可读。
- **Logo（徽标）：** 纯色底高清扁平图。
- **Location sheet（场景定妆表）：** 1 张全景确立镜头 + 2-3 张反打角度。
- **Style board（画风色板）：** 色相、材质纹理与光影氛围统一的参考帧集合。

复用产品时只保护需要延续的特征。例如更换瓶塞：`Replace the stopper of @bottle with brushed steel. Preserve the bottle silhouette and label lettering.`

## 2. Characters 工作室常驻角色三步建档

临时角色或没有 Characters 入口时可复用一张已命名的参考图。常驻角色可考虑在 `Characters` → `Create character` 中按以下流程建档：

### 第 1 步：Portrait 正面肖像（1:1）

干净的肖像参考可采用均匀布光、头肩构图、纯色背景。不带标注的设定图可使用 `No text.`。

```text
Head-and-shoulders studio portrait of [Name], [age and distinctive visual traits, hair, eyewear, surface texture]. Facing the camera, [neutral or signature expression]. Plain solid white background. No text.
```

### 第 2 步：Body 三视图（16:9）+ `Format` 按钮

在 `Body` 核对肖像是否已挂载，补充服装和道具。界面有 `Format` 时可使用，否则直接写明三视图要求：

```text
Full-body triptych, three distinct views: front facing, 3/4 side view, and back view. High resolution, flat studio lighting, consistent anatomical proportions across all views, solid white background. Wearing [exact outfit, footwear, and distinctive carried prop].
```

### 第 3 步：Voice、Character info 与后期微调

- **Select a voice（可选）：** 为角色绑定固定声线。
- **Character info（可选）：** 记录习惯动作，如 `Scratches his ear when nervous`。本镜必须出现的行为仍写进提示词。
- **随时迭代修改：** 后续需微调妆造时，随时重新打开 Characters 中对应角色，点击 Portrait 或 Body 图局部 Prompt 修改即可。
- **本人替身：** 用户可在账号资料中设置个人形象 Avatar，后续在 Prompt 中用 `@me` 直接调用。

### 角色设定图建议

| 推荐做法 | 常见问题 |
| :--- | :--- |
| 纯色白底背景 | 设定图上带文字标注 |
| 均匀平光布光 | 人物背后有杂乱场景 |
| 三视图服装与装备完全一致 | 遮挡面部或关键特征的姿势 |
| 辨识度高的清晰剪影与道具 | 单槽混入多个角色 |

*简化原则：* 若某个细微装饰在不同角度频繁出错，直接简化该特征直到剪影一目了然。

## 3. 单角色与多角色同框调度

- **单角色：** 说明资产、场景与改动，例如 `Dress @林舟 in a silver jacket. Preserve the face, pose and background.`
- **双角色同框（或角色 + 道具）：**
  1. 每个主体各自拥有独立 `@` 参考。
  2. 外貌、配色与剪影需有明显区隔。
  3. 标明相对位置，分别说明需要延续的特征。

```text
Medium shot inside [setting and lighting]. @CharA on the left, [action/pose]. @CharB on the right, [action/pose]. Preserve @CharA's freckles and @CharB's round glasses.
```

## 4. 防串脸兜底与漂移排障

- **双角色特征混合（blending）的硬解法：** 停止硬抽双人图。先只生成包含角色 A 的完整场景图，再点进 **Image Editor** 用空间定位将角色 B 局部加进画面。
- **角色或产品发生漂移：** 检查参考图是否遮挡面部或标签。换用清晰正面图，重申出现漂移的具体特征，用户要求修改的特征除外。
