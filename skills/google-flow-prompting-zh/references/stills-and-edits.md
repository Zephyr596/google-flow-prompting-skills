# 静态图生成、外部素材、文字排版与 Image Editor 局部修图

用于静态图、画面文字、上传素材、局部编辑与图片导出。

## 1. 探索 vs. 执导与五段式结构

- **探索：** 用极简短语留白，例如 `A musician on a train.`，让构图、风格与光影保留变化空间。
- **执导：** 按需组合以下要素，最重要的决定放在前面：
  1. **Composition（构图）：** 景别与视角（`Wide low-angle shot`、`Overhead view`、`Medium close-up`）。
  2. **Subject（主体）：** 镜头核心人物或物体 + 关键视觉特征（年龄、材质、颜色、器物细节）。
  3. **Action（动作/姿态）：** 正在发生的动作或具体静态姿势。
  4. **Setting（环境）：** 地点、背景元素与时间氛围。
  5. **Style & light（质感与光影）：** 媒介/胶片类型、色板、镜头景深与布光方向（如 `CineStill 800T 35mm film grain`、`warm halation`、`shallow depth of field`）。

## 2. 按需求选择出图数量

[图片生成与超分](https://support.google.com/flow/answer/16729550?hl=en)目前消耗 0 credits，但会占用每日额度。额度取决于套餐、模型或共享池以及操作类型。先看剩余额度与可用选项，不假定固定默认值。

1. **尊重指定数量：** 单张定稿建议 `x1`。只有视觉方向未定且用户需要比较构图时，才建议先出一批静帧，例如界面支持且额度足够时用 `x4`；额度紧张则减少候选。已有首帧或要求直接写视频时跳过这一步。
2. **按视觉贴合度标星：** 选最接近导演意图的帧点 Favorite，而非最花哨但跑偏的渲染图。
3. **接近定稿：** 优先用 `Reuse prompt` 比较单一变量，例如光源方向。局部改动可用 Image Editor，修改范围以用户要求为准。
4. **多维比较：** 同时探索不同地点、色板或画幅时，可参考 [Flow Agent](agent-and-tools.md)。

## 3. 文字排版与画面原文

制作海报、片名、包装标签或铭牌编号时：

1. **双引号标明原文：** 保留原文字形、拼写与标点。例如 `Center the exact title "夜班车" in the upper third. Preserve the layout of @海报底图.`
2. **新拟文案宜短。** 不自行删改用户指定的文字。
3. **指定字体形态：** 明确字形风格（`bold condensed sans`、`hand-lettered script`、`elegant serif`、`utilitarian stencil`）。
4. **锚定落位：** 写清位置（`centered on the sleeve`、`top third`、`on the brass label`、`lower third`）。
5. **校对原文：** 如果要让已有静帧动起来，先逐字校对图中文字。

*提示：* 专辑封面、方形海报与产品定妆建议在设置胶囊选用 `1:1`。

## 4. 上传外部图片与 `@` 显式绑定

通过 `+` 上传或直接拖入项目网格的图片位于左侧栏 `Uploads`。

- **命名：** 新素材可建议使用易识别的名字。提示词必须使用实际选中的 `@` 标识，不能换成猜测的译名或尚未生效的新名字。
- **四类参考职责：** 同一张参考图在不同镜头可切换承担 **Subject（主题）**、**Style（样式）**、**Composition（构图）** 或 **Light & color（光影色彩）**。
- **绑定职责：** 写明每项资产的用途，只保留与目标改动无关的属性。例如重新布光时可保护轮廓和文字，不锁定旧光线。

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
3. 指明修改区域、目标变化及需要保留的属性：

```text
Change only the yellow rotary telephone on the desk into transparent frosted cobalt-blue glass so the brass bells and wires show inside. Keep the lighting, blueprints, espresso cup, and wood grain unchanged.
```

- **利用 History 做无损分支：** 右侧 `History` 面板保存每一步缩略图，可随时回退或分叉。点击 `Done` 时选中的节点成为当前卡片；悬停中间版本点 `Save to projects` 可单独另存为独立卡片。
- **批量测材质变体：** 需给单一物体测试多种材质时，在 Flow Agent 挂载 `@资产` 批量出图，并锁定廓形与文字不变（`Make 4 material variations of @tin: ... Keep the tin's shape and embossed lettering identical.`）。

## 6. 导出与超分边界

图片超分适用于 Flow 生成图，不适用于直接上传的原图。先核对 `Download` 的可选档位与剩余额度。按当前图片限制，无订阅、Plus、Pro 最高可超分至 2K；4K 需 Ultra；8K 还要求网页端和 Nano Banana 3 原生 2K 源图。1K 超分到 2K 不属于原生 2K。
