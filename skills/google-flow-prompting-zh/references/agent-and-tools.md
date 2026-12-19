# Flow Agent 批处理协作与 Custom Tools 定制规范

当任务涉及多镜头规划、高通量探索批次、常驻项目规则卡，或将重复操作封装为参数化微应用（Custom Tool）时，遵循本参考规范（输出给 Google Flow 的英文 Brief、指令卡与 Spec 正文一律使用英文）。

## 1. Flow Agent 与 Custom Tool 的职责边界

| 维度 | Flow Agent（对话副驾驶） | Custom Tool（参数化微应用） |
| :--- | :--- | :--- |
| 交互方式 | 在 Agent 输入框/右侧栏对话协作 | 点击按钮、下拉菜单、预设条与滑块 |
| 适用场景 | 一次性规划、宽范围发散、多步分镜编排、Library 资产归档 | 同一设定**重复超过 3 次**，或需要 Flow 原生缺失的精细旋钮（如颗粒滑块、多机位网格、降帧率） |
| 权限边界 | 免费与付费均可用（Plus/Pro/Ultra 单轮最高 24 张并发） | 模板与社区工具全员可用；`Create tool` 与 `Remix` 需桌面端 Plus / Pro / Ultra 订阅 |

## 2. Flow Agent 四要素 Brief 协议

为避免 Agent 跑偏或擅自生成昂贵视频，输出给 Flow Agent 的英文 Brief 必须包含四个完整要素：

1. **Goal（目标）：** 制作内容与目标用途。
2. **Constraints（硬约束）：** 画幅、精确数量、画风与禁用项。**分镜批处理关键措辞：** 必须明确写清 `separate still images (one image per shot, not a grid)`，防止模型把多个镜头拼进一张多宫格图。
3. **References（资产绑定）：** 明确 `@` 需遵循的资产。
4. **Checkpoints（强制暂停点）：** 明确在昂贵步骤前停下等待确认（`Stop and show me the still images before generating any video.`）。

### 多镜头分镜 Agent Brief 模板

```text
I am making a [duration] [aspect ratio] [project type] for [concept]. Using @moodboard and @character, generate [N] separate [aspect ratio] still images (one image per shot, not a grid) for these key beats: 1) [beat 1], 2) [beat 2], 3) [beat 3]. Group them into a "[Collection Name]" collection. Stop and show me the [N] still images before generating any video.
```

### 宽范围批量探索模板（单轮最高 24 张）

```text
Generate [N] different image variations of [subject and concept], varying [era / lighting / camera angle / palette] with @moodboard as the lighting anchor, then group them into a "[Collection Name]" collection so I can compare.
```

## 3. Agent 控场护栏与常驻配置

- **四个监控习惯：** （1）点 `Approve` 前先审核 Agent 的执行计划（不满意点 `Reject` 修改）；（2）核对是否挂载了精确的 `@` 资产；（3）确认网格或 Library 已实际启动任务；（4）长对话一旦漂移或反复犯错，立刻点 `New session` 重开。
- **Agent Settings（滑块图标）：** 务必将 **`Confirm before generating` 设为 `Always`**，防止未经批准自动消耗额度；预设好默认图片（`Nano Banana 3`、画幅、`x1-x4`）与默认视频（`Omni 1.2 Flash`、画幅、数量）参数。
- **Agent Instructions（最多同时激活 3 张常驻指令卡）：** 建议按三个正交维度编写英文规则卡：
  - **Card 1 (Format)：** 锁死全项目默认画幅与构图基础要求。
  - **Card 2 (Style)：** 锁死胶片质感、布光基调、色板，以及 `never add text unless I ask`。
  - **Card 3 (Workflow)：** 锁死 `Show me still frames and wait for my approval before generating any video.`

## 4. Custom Tools：模板、Remix 与五段式从零新建

新建工具前优先检查桌面端左侧 `Tools` 中的现成组件：

- **官方 Templates：** `Shot Explorer`（基于单张项目图扩展多视角机位）、`Mockup`（将徽标/画面自然贴合进真实场景）、`Simple Sketch`（浏览器简笔画转成品帧）。
- **社区精选 Community：** `Grid Architect`（多角度场景网格）、`LuzRelighting`（棚拍重新布光）。

### 路径 A：Remix 增量魔改（最快）

打开模板 -> 点 `Remix` -> 通过顶部 `Tool | Edit` 切至编辑态。注意 Tool Builder 中**没有 `+` 按钮**，只需用一句英文描述增量改动：

```text
Add a Camera Lens preset bar with 24mm Wide, 50mm Anamorphic, and 85mm Telephoto chips above Perspective.
```

### 路径 B：Create tool 五段式架构说明书

从零创建工具时，严格按以下五个字段输出英文 Spec：

```text
Purpose: [One sentence stating what the tool generates or transforms.]
Inputs: [Project media picker type, e.g., an image picker for my product photo or scene still.]
Controls: [Exact dropdowns, sliders, and preset chips.]
Output: [Exact count and aspect ratio, e.g., 4 images in 16:9.]
Rules: [Invariant details that must always be preserved or avoided.]
```

### 工具测试、微调与分享纪律

1. 用顶部 `Tool | Edit` 切换至 `Tool` 视图，喂入真实项目素材测试效果。
2. 切回 `Edit` 视图，在 Tool Builder 里**每次只提一个小修改**（拒绝推倒重写）。
3. 调通后清晰命名（`输入 -> 输出`），在 `Edit description` 注明输入输出，按需开启 `Share`（可勾选 `Allow remixing`）或申请社区精选。
