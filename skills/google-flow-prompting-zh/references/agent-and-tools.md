# Flow Agent 批处理协作与 Custom Tools 定制规范

用于 Flow Agent 计划、批量任务、常驻规则与可复用的 Custom Tools。

## 1. Flow Agent 与 Custom Tool 的职责边界

| 维度 | Flow Agent（对话副驾驶） | Custom Tool（参数化微应用） |
| :--- | :--- | :--- |
| 交互方式 | 在 Agent 输入框/右侧栏对话协作 | 点击按钮、下拉菜单、预设条与滑块 |
| 适用场景 | 一次性规划、探索、分镜与资产整理 | 重复工作流或自定义控件 |
| 可用性 | 核对当前账户的对话和媒体生成额度 | 核对[工具可用性](https://support.google.com/flow/answer/17104535?hl=en)；创建工具目前要求在网页或 PC 上使用付费套餐 |

## 2. Flow Agent 四要素 Brief 协议

区分规划和生成。只要计划时写明仅返回文字分镜、不生成媒体。需要生成时说明：

1. **目标：** 交付物、受众与用途。
2. **约束：** 准确数量、画幅、风格与排除项。独立分镜可写 `separate still images (one image per shot, not a grid)`；若要拼图，则改为指定网格布局。
3. **参考：** 使用真实资产标识并说明职责，没有或不相关的素材不写。
4. **暂停点：** 在用户指定的阶段停止。只要静帧时明确禁止生成视频；直接要视频时不强加静帧审核。

### 多镜头分镜 Agent Brief 模板

```text
Generate exactly [N] separate [aspect ratio] still images (one image per shot, not a grid) for [concept]. Shots: [one description per shot]. Show me the [N] stills and stop. Do not generate video. Wait for my approval before any further generation.
```

### 批量探索

Flow Academy 提到部分付费套餐单轮最多 24 张，这是教学示例，不是稳定上限。以当前批量选项和每日图片余额为准。超出限制时建议拆批或缩小范围，不擅自改变总数。

```text
Generate [N] image variations of [subject], varying [one or more requested dimensions]. Use [actual reference] for [role]. Show the results together for comparison.
```

## 3. Agent 控场护栏与常驻配置

- 批准前核对计划、素材、数量与消耗。重复请求前先检查已有任务。
- 需要逐次确认时，建议在 [Agent 设置](https://support.google.com/flow/answer/17093911?hl=en) 中选择 `Confirm before generating = Always`。分别核对图片配额与视频 credits 预估。
- 常驻规则可按画幅、风格、流程组织，卡片数以可用位置为准。例如 `Use 16:9 unless specified otherwise.` / `Never add text unless I ask.` / `Wait for my approval before generating any video.`。仅在项目需要时设置静帧先行规则。

## 4. Custom Tools：模板、Remix 与五段式从零新建

新建类似工具前可先查看已有模板，以下示例会随界面更新：

- **官方 Templates：** `Shot Explorer`（基于单张项目图扩展多视角机位）、`Mockup`（将徽标/画面自然贴合进真实场景）、`Simple Sketch`（浏览器简笔画转成品帧）。
- **社区精选 Community：** `Grid Architect`（多角度场景网格）、`LuzRelighting`（棚拍重新布光）。

### 路径 A：Remix 增量魔改（最快）

使用当前可用的 Remix 或 Edit 入口，用一句话描述目标变化：

```text
Add a Camera Lens preset bar with 24mm Wide, 50mm Anamorphic, and 85mm Telephoto chips above Perspective.
```

### 路径 B：Create tool 五段式架构说明书

可用以下五个字段起草 `Create tool` 规格：

```text
Purpose: [One sentence stating what the tool generates or transforms.]
Inputs: [Project media picker type, e.g., an image picker for my product photo or scene still.]
Controls: [Exact dropdowns, sliders, and preset chips.]
Output: [Exact count and aspect ratio, e.g., 4 images in 16:9.]
Rules: [Invariant details that must always be preserved or avoided.]
```

### 工具测试、微调与分享纪律

1. 建议先查看用量提示，再用合适的项目素材做小规模测试。
2. 排查问题时，优先一次调整一个控件。
3. 命名并说明输入输出。是否公开分享、是否允许他人改编分别由用户决定。
