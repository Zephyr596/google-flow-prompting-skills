# Stills, Uploads, Typography, and Image Editor

Use for stills, in-frame text, uploads, targeted image edits or image exports.

## 1. Exploring vs. Directing and the 5-Part Structure

- **Exploring:** Use a minimal phrase such as `A musician on a train.` to leave framing, style and light open.
- **Directing:** Use these elements as needed, leading with the key decision:
  1. **Composition:** Framing and angle (`Wide low-angle shot`, `Overhead view`, `Medium close-up`).
  2. **Subject:** Who or what is on camera with distinct visual traits (materials, colors, age).
  3. **Action:** What is happening or exact static pose.
  4. **Setting:** Where and when the moment occurs.
  5. **Style & light:** Medium/film stock, color palette, lens feel, and light source/direction (`CineStill 800T 35mm film grain`, `warm halation`, `shallow depth of field`).

## 2. Choose the batch size

[Image generation and upscaling](https://support.google.com/flow/answer/16729550?hl=en) currently cost 0 credits but use daily quotas by plan, model or shared pool, and operation. Check remaining allowance and available settings instead of assuming a fixed default.

1. **Match the request:** For one final image, suggest `x1`. Only when the look is undecided and the user wants to compare compositions, suggest a stills-first batch such as `x4` if available and within quota. Otherwise use fewer variants. Skip this step for an existing start frame or direct video request.
2. **Shortlist by vision:** Mark the frame closest to the director's intent with Favorite, not merely the flashiest render.
3. **Near-final image:** Reuse the prompt for a single-variable adjustment such as light direction. For a localized change use Image Editor. Preserve the user's requested scope.
4. **Broader comparisons:** For multiple locations, palettes or aspect ratios, consider [Flow Agent](agent-and-tools.md).

## 3. Typography and in-frame text

For posters, labels, signage, or UI plates:

1. **Quote exact text:** Preserve the original script, spelling and punctuation. Example: `Center the exact title "夜班车" in the upper third. Preserve the layout of @海报底图.`
2. **Prefer short labels when drafting new copy.** Do not shorten supplied text without permission.
3. **Specify type style:** Name exact typography (`bold condensed sans`, `hand-lettered script`, `elegant serif`, `utilitarian stencil`).
4. **Anchor placement:** State location (`centered on the sleeve`, `top third`, `on the brass label`, `lower third`).
5. **Check spelling:** When animating a still with lettering, proofread it before animation.

*Tip:* Recommend `1:1` in the settings pill for album sleeves, posters, and packshots.

## 4. Uploading and `@` Reference Binding

Assets uploaded via `+` or dragged onto the project grid appear under `Uploads`.

- **Naming:** For new uploads, suggest descriptive names if useful. In a prompt use the actual selected `@` handle, never a guessed translation or a proposed rename.
- **Four reference roles:** A single image can serve as **Subject** (keep object/person), **Style** (look/medium/texture), **Composition** (layout/framing), or **Light & color** (mood/grade), and can switch roles across different prompts.
- **Binding:** Give each asset a role. Preserve only attributes that should survive the change. When relighting, for example, protect geometry and lettering, not the old lighting.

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
3. Identify the spatial target, describe the requested change and name the properties to preserve:

```text
Change only the yellow rotary telephone on the desk into transparent frosted cobalt-blue glass so the brass bells and wires show inside. Keep the lighting, blueprints, espresso cup, and wood grain unchanged.
```

- **History as branching:** Every edit appends a thumbnail to the right-hand `History` panel. Users can click any node to compare or branch. Clicking `Done` commits the currently selected node to the grid; hovering an intermediate thumbnail and clicking `Save to projects` pops it out as a separate card.
- **Material variations via Agent:** To test multiple materials on one uploaded object, attach `@asset` in Flow Agent and lock geometry/lettering (`Make 4 material variations of @tin: ... Keep the tin's shape and embossed lettering identical.`).

## 6. Download and Upscaling Boundary

Upscale Flow-generated images, not raw uploads. Check `Download` for eligible sizes and remaining quota. The current image limits allow up to 2K upscaling without a subscription or on Plus/Pro. 4K requires Ultra; 8K additionally requires web and a native 2K Nano Banana 3 source. A 1K image upscaled to 2K is not a native 2K source.
