# 静态图生成、外部素材、文字排版与 Image Editor 局部修图

当任务涉及静态分镜出图、上传外部参考图、画面内文字渲染或局部精修时，遵循本参考规范（最终交付给 Google Flow 的 Prompt 块一律使用英文）。

## 1. 探索 vs. 执导与五段式结构

- **探索模式（Minimal prompt）：** 仅用 3-5 个英文词（如 `A musician on a train.`），把构图、风格与光影完全交给模型发散。
- **执导模式（5-part structure）：** 按以下顺序精准拼装英文 Prompt：
  1. **Composition（构图）：** 景别与视角（`Wide low-angle shot`、`Overhead view`、`Medium close-up`）。
  2. **Subject（主体）：** 镜头核心人物或物体 + 关键视觉特征（年龄、材质、颜色、器物细节）。
  3. **Action（动作/姿态）：** 正在发生的动作或具体静态姿势。
  4. **Setting（环境）：** 地点、背景元素与时间氛围。
  5. **Style & light（质感与光影）：** 媒介/胶片类型、色板、镜头景深与布光方向（如 `CineStill 800T 35mm film grain`、`warm halation`、`shallow depth of field`）。

## 2. 静态图优先的四步低成本迭代法

静态图出图极快且算力消耗远低于视频，必须先在静态层锁死构图、光影与文字：

1. **起手开 `x4` 当草图：** 跳过默认 `x2`，在设置胶囊选中 `Nano Banana 3` + 目标画幅（`16:9`、`9:16`、`3:4` 或 `1:1`）+ `x4`，第一轮直接看四个方向的分布。
2. **按视觉贴合度标星：** 选最接近导演意图的帧点 Favorite，而非最花哨但跑偏的渲染图。
3. **80% 原则与单变量 Diff：** 画面已对 80% 时，严禁重写整段 Prompt。引导用户点 `Reuse prompt`，只输出**单变量替换补丁**（例如只改天气、光源色温或环境材质），精准归因变化。
4. **跨维度摸底转 Flow Agent：** 需要同时对比多画幅、多地貌或多种色板时，改用 Flow Agent（见 `references/agent-and-tools.md`）。

## 3. 画面内文字渲染 5 条铁律（Typography）

制作海报、片名、包装标签或铭牌编号时：

1. **英文双引号锁死原文：** 渲染文字必须放入双引号（如 `"NIGHT BUS"`）。
2. **短词优先：** 仅放标题、编号或短标签，不写长句子。
3. **指定字体形态：** 明确字形风格（`bold condensed sans`、`hand-lettered script`、`elegant serif`、`utilitarian stencil`）。
4. **锚定落位：** 写清位置（`centered on the sleeve`、`top third`、`on the brass label`、`lower third`）。
5. **进视频前校对拼写：** 拼写问题必须在静态图阶段修净，进入视频后极难修改。

*提示：* 专辑封面、方形海报与产品定妆建议在设置胶囊选用 `1:1`。

## 4. 上传外部图片与 `@` 显式绑定

通过 `+` 上传或直接拖入项目网格的图片位于左侧栏 `Uploads`。

- **语义化重命名：** 提醒用户第一时间点 `Rename` 改掉无意义文件名（如把 `IMG_2041.png` 改为 `juno_front`、`cinestill_ref`），便于 `@` 引用。
- **四类参考职责：** 同一张参考图在不同镜头可切换承担 **Subject（主题）**、**Style（样式）**、**Composition（构图）** 或 **Light & color（光影色彩）**。
- **显式绑定法则：** 严禁输出裸标签（如 `@img1 @img2 a man in a diner`）。必须写清每个 `@资产` 的职责，并附带不变锁定句：

```text
@Mateo sits in a corner vinyl booth looking out the rain-speckled window. Match the emerald-and-amber halation of @cinestill. Keep Mateo's face and corduroy jacket unchanged.
```

### 主体参考图（Subject Reference）质量红线

| 推荐标准（Do） | 避坑红线（Don't） |
| :--- | :--- |
| 清晰、光照均匀 | 场景杂乱、干扰物过多 |
| 主体正对镜头 | 主体过小或模糊 |
| 纯色无干扰背景 | 带有重度风格化滤镜 |
| 单图仅含一个主体 | 单图混入多个人物 |
| 高分辨率原图 | 带有文字叠层或水印 |

## 5. Image Editor 局部手术与 History 分支

仅需修改画面局部（支持上传图和 Flow 生成图）时，直接引导使用 Image Editor：

1. 点击网格图片打开编辑器；可按需用左侧 `Crop` 裁切（或在设置胶囊保持 `Original`）。
2. 编辑栏 `+` 号仅用于挂载辅助参考（如色卡或材质小样）。
3. 英文编辑 Prompt 必须包含三要素：**空间精确定位目标** + **单次单变量修改** + **强锁定其余区域**：

```text
Change only the yellow rotary telephone on the desk into transparent frosted cobalt-blue glass so the brass bells and wires show inside. Keep the lighting, blueprints, espresso cup, and wood grain unchanged.
```

- **利用 History 做无损分支：** 右侧 `History` 面板保存每一步缩略图，可随时回退或分叉。点击 `Done` 时选中的节点成为当前卡片；悬停中间版本点 `Save to projects` 可单独另存为独立卡片。
- **批量测材质变体：** 需给单一物体测试多种材质时，在 Flow Agent 挂载 `@资产` 批量出图，并锁定廓形与文字不变（`Make 4 material variations of @tin: ... Keep the tin's shape and embossed lettering identical.`）。

## 6. 导出与超分边界

- 支持通过 `Download` 导出 `1K Original Size`、`2K Upscaled` 或 `4K Upscaled`。
- **硬性限制：** 超分功能（Upscaling）目前**仅支持 Google Flow 生成的图片**，用户直接上传的原图无法超分。
