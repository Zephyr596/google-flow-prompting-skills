# Stills, Uploads, Typography, and Image Editor

Use this reference when generating new still frames, integrating user-uploaded images, rendering in-frame text, or performing surgical edits in Google Flow.

## 1. Exploring vs. Directing and the 5-Part Structure

- **Exploring (Open brainstorm):** 3-5 words only (for example, `A musician on a train.`). Leaves framing, style, and light open.
- **Directing (Precision control):** Build in exact order:
  1. **Composition:** Framing and angle (`Wide low-angle shot`, `Overhead view`, `Medium close-up`).
  2. **Subject:** Who or what is on camera with distinct visual traits (materials, colors, age).
  3. **Action:** What is happening or exact static pose.
  4. **Setting:** Where and when the moment occurs.
  5. **Style & light:** Medium/film stock, color palette, lens feel, and light source/direction (`CineStill 800T 35mm film grain`, `warm halation`, `shallow depth of field`).

## 2. Stills-First Batch Iteration Workflow

Stills render in seconds and consume far fewer credits than video. Lock framing, light, and lettering here first:

1. **Start with `x4`:** Override the default `x2`. In the settings pill, select `Nano Banana 3`, target aspect ratio (`16:9`, `9:16`, `3:4`, or `1:1`), and `x4` to inspect range immediately.
2. **Shortlist by vision:** Mark the frame closest to the director's intent with Favorite, not merely the flashiest render.
3. **80% rule (Single-variable diff):** Never restart from scratch when a frame is 80% right. Instruct the user to click `Reuse prompt` and supply a diff changing **one variable only** (such as weather, lighting angle, or palette) so cause and effect stay isolated.
4. **Wide multi-dimension exploration:** When comparing multiple aspect ratios, locations, or palettes at once, switch to Flow Agent (see `references/agent-and-tools.md`).

## 3. Typography and In-Frame Text (5 Rules)

For posters, labels, signage, or UI plates:

1. **Quote exact text:** Enclose every rendered word in double quotes (`"NIGHT BUS"`).
2. **Keep text short:** Use short titles, codes, or labels rather than full sentences.
3. **Specify type style:** Name exact typography (`bold condensed sans`, `hand-lettered script`, `elegant serif`, `utilitarian stencil`).
4. **Anchor placement:** State location (`centered on the sleeve`, `top third`, `on the brass label`, `lower third`).
5. **Proofread before video:** Fix spelling errors in the still first; text errors are much harder to fix once animated.

*Tip:* Recommend `1:1` in the settings pill for album sleeves, posters, and packshots.

## 4. Uploading and `@` Reference Binding

Assets uploaded via `+` or dragged onto the project grid appear under `Uploads`.

- **Semantic naming first:** Always recommend renaming cryptic files (`IMG_2041.png`) via `Rename` to short semantic handles (`juno_front`, `cinestill_ref`) for clean `@` mentions.
- **Four reference roles:** A single image can serve as **Subject** (keep object/person), **Style** (look/medium/texture), **Composition** (layout/framing), or **Light & color** (mood/grade), and can switch roles across different prompts.
- **Explicit binding rule:** Never output bare tags like `@img1 @img2 a man in a diner`. State each `@asset`'s exact job AND lock what must stay unchanged:

```text
@Mateo sits in a corner vinyl booth looking out the rain-speckled window. Match the emerald-and-amber halation of @cinestill. Keep Mateo's face and corduroy jacket unchanged.
```

### Subject Reference Quality Standard

| Do | Don't |
| :--- | :--- |
| Clear and evenly lit | Busy or cluttered scenes |
| Subject facing the camera | Tiny or blurry subjects |
| Plain, uncluttered background | Heavy color filters |
| One subject per reference | Several people in one image |
| High resolution | Text overlays or watermarks |

## 5. Image Editor Surgical Edits and History Branching

Use Image Editor (works on both generated and uploaded images) to fix or swap a single detail without regenerating the scene:

1. Open the image tile on the project grid; optionally use `Crop` on the left toolbar (or keep `Original` in settings pill).
2. Use `+` in the editor prompt bar ONLY to attach an auxiliary reference (such as a color swatch or material sample).
3. Write a surgical prompt with 3 elements: **spatial target** + **one specific change** + **explicit preservation clause**:

```text
Change only the yellow rotary telephone on the desk into transparent frosted cobalt-blue glass so the brass bells and wires show inside. Keep the lighting, blueprints, espresso cup, and wood grain unchanged.
```

- **History as branching:** Every edit appends a thumbnail to the right-hand `History` panel. Users can click any node to compare or branch. Clicking `Done` commits the currently selected node to the grid; hovering an intermediate thumbnail and clicking `Save to projects` pops it out as a separate card.
- **Material variations via Agent:** To test multiple materials on one uploaded object, attach `@asset` in Flow Agent and lock geometry/lettering (`Make 4 material variations of @tin: ... Keep the tin's shape and embossed lettering identical.`).

## 6. Download and Upscaling Boundary

- Export via `Download` in `1K Original Size`, `2K Upscaled`, or `4K Upscaled`.
- **Hard limitation:** Upscaling is available **only for images generated inside Google Flow**, not for user-uploaded files.
