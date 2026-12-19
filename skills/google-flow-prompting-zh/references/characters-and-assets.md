# 可复用资产与 Characters 角色建档规范

当项目需要跨多镜头复用产品、道具、场景、画风或常驻角色时，遵循本参考规范（所有可复制 Prompt 块一律输出英文）。

## 1. 非角色可复用资产与集合归档

对于不需要绑定声线和行为记忆的道具、徽标、场景与色板，在网格保留干净单图或参考表，通过 `Rename` 命名以便 `@` 调用，并在 `Library -> + Create collection` 归档为成套项目资产包：

- **Product card（产品/道具卡）：** 1-3 个角度的干净图，表面编号或标签清晰可读。
- **Logo（徽标）：** 纯色底高清扁平图。
- **Location sheet（场景定妆表）：** 1 张全景确立镜头 + 2-3 张反打角度。
- **Style board（画风色板）：** 色相、材质纹理与光影氛围统一的参考帧集合。

调度复用道具时，必须显式锁定其标志性物理特征（`Keep the terracotta stopper, label, and lettering of @bottle exactly as shown.`）。

## 2. Characters 工作室常驻角色三步建档

一次性配角用网格单图即可；跨多镜头出现的常驻主角必须进入左侧栏 `Characters`（或 `+ -> Characters -> Create character`）建档：

### 第 1 步：Portrait 正面肖像（1:1）

先锁死五官与材质细节。必须写明头肩构图、正对镜头、纯白底与 `No text.`：

```text
Head-and-shoulders studio portrait of [Name], [age and distinctive visual traits, hair, eyewear, surface texture]. Facing the camera, [neutral or signature expression]. Plain solid white background. No text.
```

### 第 2 步：Body 三视图（16:9）+ `Format` 按钮

切换至 `Body` 槽（Flow 自动挂载 Portrait 锁脸）。仅需写出核心服装与随身道具，并提示用户点击输入框内的 **`Format`** 按钮，由系统自动扩写为纯白底三视图：

```text
Full-body triptych, three distinct views: front facing, 3/4 side view, and back view. High resolution, flat studio lighting, consistent anatomical proportions across all views, solid white background. Wearing [exact outfit, footwear, and distinctive carried prop].
```

### 第 3 步：Voice、Character info 与后期微调

- **Select a voice（可选）：** 为角色绑定固定声线。
- **Character info（可选）：** 写入标志性小动作或性格习惯（如 `Scratches his ear when nervous`）。Flow Agent 会记住这些行为特征，在后续编排场景时自然织入。
- **随时迭代修改：** 后续需微调妆造时，随时重新打开 Characters 中对应角色，点击 Portrait 或 Body 图局部 Prompt 修改即可。
- **本人替身：** 用户可在账号资料中设置个人形象 Avatar，后续在 Prompt 中用 `@me` 直接调用。

### 角色建档红线表

| 必须做到（Do） | 严禁出现（Don't） |
| :--- | :--- |
| 纯色白底背景 | 设定图上带文字标注 |
| 均匀平光布光 | 人物背后有杂乱场景 |
| 三视图服装与装备完全一致 | 遮挡面部或关键特征的姿势 |
| 辨识度高的清晰剪影与道具 | 单槽混入多个角色 |

*简化原则：* 若某个细微装饰在不同角度频繁出错，直接简化该特征直到剪影一目了然。

## 3. 单角色与多角色同框调度

- **单角色入镜：** 调用 `@Character`，写明新环境与匹配的光影，句尾强制锁定（`Do not change anything about @Character.`）。
- **双角色同框（或角色 + 道具）：**
  1. 每个主体各自拥有独立 `@` 参考。
  2. 外貌、配色与剪影需有明显区隔。
  3. **强制左右站位锚定**（`@CharA on the left ... @CharB on the right ...`），句尾附 `Keep both characters unchanged.`

```text
Medium shot inside [setting and lighting]. @CharA on the left, [action/pose]. @CharB on the right, [action/pose]. [Lens/style]. Keep both characters unchanged.
```

## 4. 防串脸兜底与漂移排障

- **双角色特征混合（blending）的硬解法：** 停止硬抽双人图。先只生成包含角色 A 的完整场景图，再点进 **Image Editor** 用空间定位将角色 B 局部加进画面。
- **跨帧漂移排障：** 优先检查源参考图是否遮挡了正脸或关键标签。替换为清晰、正面、纯底的高分原图，在画面中保持主体足够突出，并补全 `Keep everything else unchanged.`
