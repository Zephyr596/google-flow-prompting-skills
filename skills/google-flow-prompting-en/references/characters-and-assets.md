# Reusable References and Characters Studio

Use for recurring products, locations, style boards or cast across stills and video.

## 1. Non-Character Reusable Assets and Collections

For props, brands, sets, and look-dev guides, build clean single images or reference sheets on the project grid, rename them cleanly for `@` mentions, and organize project kits into Collections (`Library -> + Create collection`):

- **Product card:** Clean photos from 1-3 angles with sharp, readable labels.
- **Logo:** High-resolution flat graphic on a plain solid ground.
- **Location sheet:** One wide establishing view plus 2-3 reverse angles.
- **Style board:** Curated frames sharing palette, texture, and lighting mood.

For a recurring product, preserve only the relevant details. For example, when changing the stopper: `Replace the stopper of @bottle with brushed steel. Preserve the bottle silhouette and label lettering.`

## 2. Building Recurring Cast in Characters Studio

A named reference image can be enough for a one-off or when Characters is unavailable. For a recurring cast, consider `Characters` → `Create character` and the following workflow:

### Step 1: Portrait (1:1)

For a clean portrait reference, try even lighting, head-and-shoulders framing and a plain background. Use `No text.` for an unlabeled sheet.

```text
Head-and-shoulders studio portrait of [Name], [age and distinctive visual traits, hair, eyewear, surface texture]. Facing the camera, [neutral or signature expression]. Plain solid white background. No text.
```

### Step 2: Body Triptych (16:9) + `Format` Button

In `Body`, check that the portrait is attached. Supply outfit and props. Use `Format` if available, or describe the triptych explicitly:

```text
Full-body triptych, three distinct views: front facing, 3/4 side view, and back view. High resolution, flat studio lighting, consistent anatomical proportions across all views, solid white background. Wearing [exact outfit, footwear, and distinctive carried prop].
```

### Step 3: Voice, Character Info, and Ongoing Edits

- **Select a voice (optional):** Bind a consistent vocal identity.
- **Character info (optional):** Record mannerisms such as `Scratches his ear when nervous`. Repeat any behavior essential to the shot in its prompt.
- **Non-destructive updates:** Reopen any saved character in `Characters`, click either the Portrait or Body image, and prompt targeted edits anytime.
- **Self avatar:** Users can configure a personal likeness Avatar in account settings and invoke it with `@me`.

### Character sheet guidelines

| Prefer | Avoid |
| :--- | :--- |
| Plain solid white background | Text labels on the sheet |
| Even, flat studio lighting | Busy scenes behind the character |
| Identical outfit across all three body views | Poses hiding face or key features |
| Distinctive, unmistakable silhouette and props | Multiple characters in one slot |

*Simplification rule:* If a subtle detail gets misread across angles, simplify the design until its silhouette is unmistakable.

## 3. Staging Characters and Multi-Subject Shots

- **Single character:** Name the asset, setting and intended change. Example: `Dress @林舟 in a silver jacket. Preserve the face, pose and background.`
- **Two characters (or character + product):**
  1. Give each subject its own dedicated `@` reference.
  2. Ensure visually distinct silhouettes, colors, or outfits.
  3. Anchor relative positions and specify the persistent traits of each subject.

```text
Medium shot inside [setting and lighting]. @CharA on the left, [action/pose]. @CharB on the right, [action/pose]. Preserve @CharA's freckles and @CharB's round glasses.
```

## 4. Anti-Blending Fallback and Drift Troubleshooting

- **If two characters blend features:** Stop retrying multi-character generation. Generate the scene with Character A alone first, then open that still in **Image Editor** and add Character B spatially.
- **If a character or product drifts:** Check the source for an obscured face or label. Use a clear front view and restate the exact trait that drifted, unless it is the requested edit.
