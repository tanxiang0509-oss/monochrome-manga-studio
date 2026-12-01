# Modular Prompt Assembly Templates

Assemble every image generation brief from 6 clean blocks:
`[Format & Canvas]` + `[Style DNA & Reference Anchoring]` + `[Subject & Facial Archetype]` + `[Hairstyle]` + `[Pose, Angle & Lighting]` + `[Color Mode & Purity Constraints]`.

---

## 1. Base Style DNA Block (Always Include)

```text
Raw hand-drawn Japanese seinen manga ink illustration matching the expressive rough G-pen linework, bold solid sumi-black fills, crisp thin white hair-highlight slits, minimal flat cool-grey shadow accents, and generous pure stark white negative space (#FFFFFF) of the style anchor. High-contrast graphic chiaroscuro shadows, clean manuscript paper aesthetic, no soft airbrushed CGI shading, no grey muddy background, no comic borders, no text, no watermark.
```

---

## 2. Format Modules

### A. 1:1 Square / Circular Avatar
```text
1:1 square high-resolution medium-close bust anime avatar portrait, camera zoomed out slightly so the entire hair crown and spiky tips sit comfortably inside the canvas with clear pure stark white breathing space above the head (never touching or clipping the top edge), cleanly centered for both square and inscribed circular profile crops. Anchored cleanly at the bottom edge by a minimalist solid-black structured high-collar coat or turtleneck silhouette drawn with rough expressive ink contours.
```

### B. 9:16 Vertical Phone Wallpaper
```text
9:16 vertical high-resolution editorial monochrome manga phone wallpaper. Reserve the upper 32% of the canvas as pure stark white minimalist negative space for clean lock-screen clock legibility. Position the character dramatically across the middle-to-lower two-thirds in a striking bust or upper-body composition, with a bold solid-black coat or draped high-collar silhouette dissolving cleanly into raw expressive ink strokes near the bottom edge.
```

---

## 3. Color Mode Modules

### A. Pure Monochrome (Default)
```text
Strictly pure black-and-white monochrome palette (only solid black ink, pure stark white paper, and minimal crisp neutral light-grey cel/wash shadows on the neck and cheekbone). Strictly zero colored pixels anywhere in the image.
```

### B. Monochrome + Single-Color Accent
Replace `<ACCENT_COLOR>` (e.g., `deep crimson red`, `icy electric cobalt blue`, `cold violet`, `muted amber gold`):
```text
95% pure high-contrast black-and-white monochrome manga ink art with ONE surgical single-color accent: render ONLY the character's irises in vivid <ACCENT_COLOR> (subtle sharp luminous contrast against the stark black lashes and pure white face). Keep hair, skin, coat, shadows, and stark white background strictly black-and-white with zero color bleed.
```

---

## 4. Purity / Detail Modules

### A. Ultra-Pure Minimalist (Zero Accessories)
```text
Strictly ZERO accessories and ZERO props: no earrings, no glasses, no necklaces, no bandages, no scars, no headphones, no background objects. Purely rely on sharp facial structure, intense gaze, hair silhouette, and graphic black-and-white shadow contrast to carry the entire presence.
```

### B. Restrained Minimalist Accent (Only When User Requests)
```text
Keep framing ultra-minimalist and clean against the pure stark white background, incorporating ONLY the user-requested subtle signature detail: <USER_REQUESTED_DETAIL>. No extra unrequested clutter or props.
```

---

## 5. High-Impact Variation Trios (For Parallel 3-Variant Generation)

When the user asks for creative variety, pair 3 distinct **Hairstyle × Camera Angle** combinations:

| Variant | Hairstyle | Pose / Camera Angle | Mood & Lighting |
| :--- | :--- | :--- | :--- |
| **V1 — Wolf-Cut Glimpse** | Sharp dynamic layered black wolf-cut with spiky ink tips, parted cleanly to reveal eyes | Side-back view looking sharply back over a broad dark-clad shoulder, chin slightly tucked | Cold intimidating downward glance; crisp grey neck shadow + bold coat collar |
| **V2 — Short Swept-Back Profile** | Crisp short tousled undercut / semi-swept-back black hair with 2–3 loose ink strands near temple | Tight 3/4 profile close-up, eyes slicing sharply sideways toward the viewer | Strong graphic diagonal shadow slicing across cheekbone and nose; mature commanding stoicism |
| **V3 — Half-Covered Eye Frontal** | Slightly longer razor-layered messy black hair with jagged bangs half-veiling one eye | Subtle low-angle near-frontal portrait, chin slightly raised looking coldly down at the viewer | Deep solid-black ink shadow under jaw & collarbone; quiet aloof superiority |
| **V4 — Wind-Swept Side Profile** *(great for 9:16)* | Medium-long sharp black strands swept sideways by unseen wind across the collar | Clean side-to-3/4 profile glancing subtly over the shoulder, dark coat collar slightly raised | Dramatic stark contrast between flowing black hair ink silhouette and vast pure white negative space |

---

## 6. Reference-Image Transfer Recipes (Path A)

Always state explicitly how each reference image is used so the image generator never mixes up roles:

### Recipe A1 — Borrow Pose & Expression Only (Transform Into Monochrome Ink Style)
- **Inputs**: User's uploaded image (`<USER_REF>`) + Bundled style anchor (`./examples/v1-wolfcut-glimpse.jpg` or closest match).
- **Instruction block**:
  ```text
  Use `<USER_REF>` strictly for the exact head tilt, shoulder posture, camera angle, and facial expression/gaze. Re-render the entire artwork in the exact raw black-and-white Japanese seinen manga ink style, line weight, solid black fills, and pure white negative space of the style anchor `<STYLE_ANCHOR>`. Do NOT copy `<USER_REF>`'s original coloring, background, or rendering medium.
  ```

### Recipe A2 — Borrow User's Art Style, Redesign Pose/Hair/Archetype
- **Inputs**: User's uploaded image (`<USER_REF>`).
- **Instruction block**:
  ```text
  Closely preserve the raw hand-drawn ink brushwork, line roughness, contrast ratio, and monochrome aesthetic of `<USER_REF>`, while redesigning the character's hairstyle, pose, camera angle, and facial bone structure according to the specifications below.
  ```

### Recipe A3 — Photo-to-Monochrome-Manga Stylization (User Selfie / Portrait Photo)
- **Inputs**: User's photo (`<USER_REF>`) + Bundled style anchor (`<STYLE_ANCHOR>`).
- **Instruction block**:
  ```text
  Translate the person's recognizable hair silhouette, general facial proportions, gaze direction, and vibe from `<USER_REF>` into a stylized, sharp high-contrast Japanese seinen manga ink portrait matching `<STYLE_ANCHOR>`. Prioritize iconic manga stylization, clean angular linework, and graphic black-and-white ink balance over literal photographic realism; remove photographic background clutter completely into pure stark white negative space.
  ```
