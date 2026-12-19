# Reusable References and Characters Studio

Use this reference when designing recurring products, locations, style boards, or cast members that must stay visually consistent across multiple stills and video clips.

## 1. Non-Character Reusable Assets and Collections

For props, brands, sets, and look-dev guides, build clean single images or reference sheets on the project grid, rename them cleanly for `@` mentions, and organize project kits into Collections (`Library -> + Create collection`):

- **Product card:** Clean photos from 1-3 angles with sharp, readable labels.
- **Logo:** High-resolution flat graphic on a plain solid ground.
- **Location sheet:** One wide establishing view plus 2-3 reverse angles.
- **Style board:** Curated frames sharing palette, texture, and lighting mood.

When staging a reusable product, explicitly lock its signature physical details (`Keep the terracotta stopper, label, and lettering of @bottle exactly as shown.`).

## 2. Building Recurring Cast in Characters Studio

Use a single named grid image only for quick one-off characters. For any recurring cast member used across images and videos, open `Characters` in the left sidebar (or `+ -> Characters -> Create character`) and run the 3-step setup:

### Step 1: Portrait (1:1)

Lock facial identity and material texture first. Always specify head-and-shoulders framing, facing the camera, plain solid white background, and `No text.`

```text
Head-and-shoulders studio portrait of [Name], [age and distinctive visual traits, hair, eyewear, surface texture]. Facing the camera, [neutral or signature expression]. Plain solid white background. No text.
```

### Step 2: Body Triptych (16:9) + `Format` Button

Switch to the `Body` slot (Google Flow auto-attaches the Portrait to lock the face). Provide concise outfit and prop details, and instruct the user to click the **`Format`** button inside the prompt bar so Flow expands it into a full 3-view triptych:

```text
Full-body triptych, three distinct views: front facing, 3/4 side view, and back view. High resolution, flat studio lighting, consistent anatomical proportions across all views, solid white background. Wearing [exact outfit, footwear, and distinctive carried prop].
```

### Step 3: Voice, Character Info, and Ongoing Edits

- **Select a voice (optional):** Bind a consistent vocal identity.
- **Character info (optional):** Record short behavioral quirks or mannerisms (for example, `Scratches his ear when nervous`). Flow Agent remembers these traits and weaves them into future scenes automatically.
- **Non-destructive updates:** Reopen any saved character in `Characters`, click either the Portrait or Body image, and prompt targeted edits anytime.
- **Self avatar:** Users can configure a personal likeness Avatar in account settings and invoke it with `@me`.

### Character Sheet Quality Rules

| Do | Don't |
| :--- | :--- |
| Plain solid white background | Text labels on the sheet |
| Even, flat studio lighting | Busy scenes behind the character |
| Identical outfit across all three body views | Poses hiding face or key features |
| Distinctive, unmistakable silhouette and props | Multiple characters in one slot |

*Simplification rule:* If a subtle detail gets misread across angles, simplify the design until its silhouette is unmistakable.

## 3. Staging Characters and Multi-Subject Shots

- **Single character placement:** Invoke `@Character`, describe the new setting and matching scene lighting, and append a hard lock (`Do not change anything about @Character.`).
- **Two characters (or character + product):**
  1. Give each subject its own dedicated `@` reference.
  2. Ensure visually distinct silhouettes, colors, or outfits.
  3. **Anchor left and right positions explicitly** (`@Sora on the left... @Bram on the right...`) and end with `Keep both characters unchanged.`

```text
Medium shot inside [setting and lighting]. @CharA on the left, [action/pose]. @CharB on the right, [action/pose]. [Lens/style]. Keep both characters unchanged.
```

## 4. Anti-Blending Fallback and Drift Troubleshooting

- **If two characters blend features:** Stop retrying multi-character generation. Generate the scene with Character A alone first, then open that still in **Image Editor** and add Character B spatially.
- **If a character or product drifts across frames:** Audit the source reference first. Drift usually happens when the reference obscures the face or label. Replace with a sharp, front-facing, plain-background reference, keep the subject prominent in frame, and include `Keep everything else unchanged.`
