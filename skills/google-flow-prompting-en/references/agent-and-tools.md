# Flow Agent Collaboration and Custom Tools

Use this reference when orchestrating multi-shot workflows, running high-volume exploration batches, configuring standing project rules, or turning repeatable setups into Custom Tools.

## 1. Flow Agent vs. Custom Tool Decision Boundary

| Capability | Flow Agent (Conversational Partner) | Custom Tool (Reusable Mini-App) |
| :--- | :--- | :--- |
| Interaction | Chat in Agent prompt box / side panel | Click buttons, dropdowns, presets, sliders |
| Best for | One-off planning, wide brainstorming, multi-step shot lists, Library organization | Workflows repeated **3+ times**, or custom controls Flow lacks natively (e.g., grain slider, angle grid, frame-rate step) |
| Plan access | Free + Paid (up to 24 images/turn on Plus/Pro/Ultra) | Templates & Community: All users. `Create tool` & `Remix`: Plus, Pro, Ultra on desktop |

## 2. The 4-Part Flow Agent Brief

When drafting instructions for the user to send to Flow Agent, include all four pillars so the agent stays predictable and does not burn video credits prematurely:

1. **Goal:** What is being made and for what purpose/audience.
2. **Constraints:** Aspect ratio, exact count, style, and exclusions. **Critical wording for shot lists:** Explicitly write `separate still images (one image per shot, not a grid)` so Flow outputs individual tiles instead of a collage.
3. **References:** Exact `@` assets to attach and follow.
4. **Checkpoints:** Explicit stop gate before expensive steps (`Stop and show me the still images before generating any video.`).

### Example Multi-Shot Agent Brief Template

```text
I am making a [duration] [aspect ratio] [project type] for [concept]. Using @moodboard and @character, generate [N] separate [aspect ratio] still images (one image per shot, not a grid) for these key beats: 1) [beat 1], 2) [beat 2], 3) [beat 3]. Group them into a "[Collection Name]" collection. Stop and show me the [N] still images before generating any video.
```

### Wide Exploration Batch Pattern

For early concept divergence (Plus/Pro/Ultra supports up to 24 per turn):

```text
Generate [N] different image variations of [subject and concept], varying [era / lighting / camera angle / palette] with @moodboard as the lighting anchor, then group them into a "[Collection Name]" collection so I can compare.
```

## 3. Agent Control Guardrails and Standing Settings

Remind users to enforce these controls during multi-step sessions:

- **Four monitoring habits:** (1) Review the Agent's plan before clicking `Approve` (or `Reject` to revise); (2) Verify it attached the exact `@` asset; (3) Confirm jobs actually appear on the grid or in Library; (4) Click `New session` immediately if a long chat drifts or repeats a mistake.
- **Agent Settings (sliders icon):** Keep **`Confirm before generating` set to `Always`** so the agent cannot spend credits without approval. Configure default Image (`Nano Banana 3`, ratio, `x1-x4`) and Video (`Omni 1.2 Flash`, ratio, count) presets.
- **Agent Instructions (up to 3 active standing cards):** Draft concise, non-overlapping project rules across three cards:
  - **Card 1 (Format):** Default aspect ratio and output framing rules.
  - **Card 2 (Style):** Standing film stock, lighting tone, palette, and `never add text unless I ask`.
  - **Card 3 (Workflow):** `Show me still frames and wait for my approval before generating any video.`

## 4. Custom Tools: Starter Templates, Remix, and From-Scratch Specs

Always check built-in `Tools` (desktop left sidebar) before building from scratch:

- **Templates:** `Shot Explorer` (spin any project image across new camera angles), `Mockup` (composite labels/logos onto real surfaces), `Simple Sketch` (rough browser sketch -> finished frame).
- **Community:** `Grid Architect` (multi-angle scene grids), `LuzRelighting` (studio relighting).

### Path A: Remix an Existing Template (Fastest)

Open a template -> click `Remix` -> switch to `Edit` via the `Tool | Edit` toggle. Note there is **no `+` button** in Tool Builder. Write one concise delta sentence describing only what to add or change:

```text
Add a Camera Lens preset bar with 24mm Wide, 50mm Anamorphic, and 85mm Telephoto chips above Perspective.
```

### Path B: Create Tool From Scratch (5-Part Spec)

When writing a `Create tool` prompt from scratch, use this exact 5-part blueprint:

```text
Purpose: [One sentence stating what the tool generates or transforms.]
Inputs: [Project media picker type, e.g., an image picker for my product photo or scene still.]
Controls: [Exact dropdowns, sliders, and preset chips.]
Output: [Exact count and aspect ratio, e.g., 4 images in 16:9.]
Rules: [Invariant details that must always be preserved or avoided.]
```

### Tool Iteration and Sharing Discipline

1. Test with real project media in `Tool` view using the `Tool | Edit` toggle.
2. Switch to `Edit` view and request **one small adjustment per turn** (never rewrite the whole spec at once).
3. Rename clearly (`Input -> Output`), document inputs/outputs in `Edit description`, and optionally enable `Share` (with `Allow remixing`) or apply to Community.
