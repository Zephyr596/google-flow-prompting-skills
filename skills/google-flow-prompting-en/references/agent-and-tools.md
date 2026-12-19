# Flow Agent Collaboration and Custom Tools

Use for Flow Agent plans, batches, standing rules and reusable Custom Tools.

## 1. Flow Agent vs. Custom Tool Decision Boundary

| Capability | Flow Agent (Conversational Partner) | Custom Tool (Reusable Mini-App) |
| :--- | :--- | :--- |
| Interaction | Chat in Agent prompt box / side panel | Click buttons, dropdowns, presets, sliders |
| Best for | One-off planning, exploration, shot lists and organization | Repeated workflows or custom controls |
| Access | Check the active account's query and media limits | Check [Tools availability](https://support.google.com/flow/answer/17104535?hl=en); building currently requires a paid plan on web or PC |

## 2. The 4-Part Flow Agent Brief

Separate planning from generation. For a plan only, ask for a written shot list and no media generation. For a generation brief, specify:

1. **Goal:** Deliverable, audience and purpose.
2. **Constraints:** Exact count, format, look and exclusions. For individual storyboard tiles say `separate still images (one image per shot, not a grid)`. For a requested contact sheet, specify its layout instead.
3. **References:** Use real handles and state each role. Omit missing or irrelevant inputs.
4. **Checkpoint:** Stop at the requested stage. For stills-only work, explicitly rule out video. Do not add a stills requirement to a direct video brief.

### Example Multi-Shot Agent Brief Template

```text
Generate exactly [N] separate [aspect ratio] still images (one image per shot, not a grid) for [concept]. Shots: [one description per shot]. Show me the [N] stills and stop. Do not generate video. Wait for my approval before any further generation.
```

### Wide exploration batches

Flow Academy illustrates up to 24 images per turn on some paid plans. This is not a guaranteed limit. Check current batch options and daily image quota. If the requested count exceeds either, propose smaller batches or a reduced scope; do not silently change the total.

```text
Generate [N] image variations of [subject], varying [one or more requested dimensions]. Use [actual reference] for [role]. Show the results together for comparison.
```

## 3. Agent Control Guardrails and Standing Settings

- Review the Agent plan, referenced assets, count and cost before approving. Check existing jobs before repeating a request.
- In [Agent settings](https://support.google.com/flow/answer/17093911?hl=en), recommend `Confirm before generating = Always` for approval-sensitive workflows. Check image quotas and video credit estimates separately.
- Organize standing instructions by format, style and workflow as useful, within the available slots. Examples: `Use 16:9 unless specified otherwise.` / `Never add text unless I ask.` / `Wait for my approval before generating any video.` Reserve stills-first rules for projects that require them.

## 4. Custom Tools: Starter Templates, Remix, and From-Scratch Specs

Check available templates before building a similar tool. Examples may change:

- **Templates:** `Shot Explorer` (spin any project image across new camera angles), `Mockup` (composite labels/logos onto real surfaces), `Simple Sketch` (rough browser sketch -> finished frame).
- **Community:** `Grid Architect` (multi-angle scene grids), `LuzRelighting` (studio relighting).

### Path A: Remix an Existing Template (Fastest)

Use the available Remix or Edit controls, then describe the desired change in one sentence:

```text
Add a Camera Lens preset bar with 24mm Wide, 50mm Anamorphic, and 85mm Telephoto chips above Perspective.
```

### Path B: Create Tool From Scratch (5-Part Spec)

A useful starting spec for `Create tool`:

```text
Purpose: [One sentence stating what the tool generates or transforms.]
Inputs: [Project media picker type, e.g., an image picker for my product photo or scene still.]
Controls: [Exact dropdowns, sliders, and preset chips.]
Output: [Exact count and aspect ratio, e.g., 4 images in 16:9.]
Rules: [Invariant details that must always be preserved or avoided.]
```

### Tool Iteration and Sharing Discipline

1. Suggest a small test with suitable project media after checking any usage warning.
2. Refine one control at a time when diagnosing an issue.
3. Name the tool and document its inputs and outputs. Treat public sharing and remix permissions as separate decisions.
