---
name: monochrome-manga-studio
description: >-
  High-contrast minimalist monochrome Japanese manga character studio for custom
  1:1 anime avatars and 9:16 phone wallpapers, supporting both Pure Black-and-White
  ink and Monochrome + Single-Color Accent modes. Use whenever the user wants a
  custom monochrome/black-and-white anime avatar or wallpaper, asks the agent to
  interview them to customize an anime profile picture, or uploads a reference
  image to borrow its pose, expression, hairstyle, or style for a stark ink
  manga illustration (黑白漫画头像/壁纸定制、极简日漫风、参考图借姿势表情风格出图).
---

# Monochrome Manga Studio (黑白漫画角色工坊)

A repeatable studio workflow for generating iconic, high-contrast minimalist Japanese seinen/indie manga character illustrations (1:1 avatars and 9:16 phone wallpapers) in **Pure Monochrome** or **Monochrome + Single-Color Accent** modes.

## When to Activate

Activate this skill when the user asks to:
- Customize a monochrome / black-and-white anime avatar or phone wallpaper.
- Have you ask questions to design a personalized anime character / PFP.
- Re-imagine an uploaded image's **pose**, **expression**, **hairstyle**, or **art style** into stark high-contrast hand-drawn Japanese manga ink art.
- Iterate on existing monochrome manga renders (e.g., rougher ink, inverted dark background, crimson eye accent, or extending a 1:1 avatar into a matching 9:16 wallpaper).

---

## Core Workflow (5 Stages)

### Stage 1 — Route by Input Mode

Inspect the user's message and any uploaded image first, then choose the leanest path:

1. **Path A — Reference-Driven (参考图驱动)**: The user uploaded one or more reference images.
   - Visually inspect the uploaded image(s) carefully. Note pose/camera angle, facial expression, hairstyle, gender/aura, clothing collar, and linework style.
   - If the user did not explicitly say what to keep vs. change, run **1 concise intake round** (see [references/intake-questions.md](./references/intake-questions.md) — Section A) to confirm:
     - What to borrow from the reference (pose & angle / expression & gaze / hairstyle / raw ink style / full character redesign).
     - Format (1:1 avatar vs. 9:16 wallpaper) & Color Mode (Pure B&W vs. Single-Color Accent).
     - Target aura/gender & purity (zero accessories vs. subtle details).
2. **Path B — Questionnaire-Driven (交互问卷定制)**: No reference image and the request is open-ended (e.g., "帮我定制一个动漫头像，可以问我几个问题").
   - Run **Round 1** from [references/intake-questions.md](./references/intake-questions.md) — Section B using the host's structured question tool (e.g., `ask_question`) or crisp numbered multiple-choice options.
   - Only ask a short **Round 2** if the user asks to fine-tune hairstyle, camera angle, or micro-expressions before generating. Never turn intake into a long form (max 2 rounds total).
3. **Path C — Direct Fast-Track (极速直出)**: The user already gave concrete preferences (e.g., "1:1 纯黑白冷酷短发侧颜头像，不要饰品").
   - Skip redundant questions and move straight to Stage 2.

---

### Stage 2 — Assemble Style-Locked Prompts

Before generating, read:
- [references/style-dna.md](./references/style-dna.md) for the exact ink linework, value contrast, shadow geometry, negative space, and anti-slop rules.
- [references/prompt-templates.md](./references/prompt-templates.md) to compose modular prompts for the requested format (`1:1` or `9:16`), color mode (`Pure B&W` or `Single-Color Accent`), and reference-transfer recipe.

**Style Anchor Strategy**:
- Bundled canonical style anchors live in `./examples/`:
  - *Pure Monochrome anchors*:
    - [v1-wolfcut-glimpse.jpg](./examples/v1-wolfcut-glimpse.jpg) — Wolf-cut over-the-shoulder downward glance (sharp layered ink, high collar).
    - [v2-short-profile.jpg](./examples/v2-short-profile.jpg) — Short swept-back undercut 3/4 profile (strong diagonal face shadow, crisp jawline).
    - [v3-long-frontal.jpg](./examples/v3-long-frontal.jpg) — Tousled long layered bangs half-covering one eye, chin-up near-frontal gaze.
  - *Single-Color Accent anchors (Crimson Eyes)*:
    - [v4-crimson-female-profile.jpg](./examples/v4-crimson-female-profile.jpg) — Sharp aloof female 3/4 profile, diagonal grey cheek shadow, crimson irises.
    - [v5-crimson-female-frontal.jpg](./examples/v5-crimson-female-frontal.jpg) — Enigmatic long-haired female chin-up frontal, half-covered eye, crimson irises.
    - [v6-crimson-youth-glimpse.jpg](./examples/v6-crimson-youth-glimpse.jpg) — Cool detached youth over-the-shoulder glance, fine neck hatching, crimson irises.
- When generating without a user-uploaded style reference (or when transferring ONLY pose/expression from a photo or colored image into this skill's signature monochrome ink style), pass the closest bundled example path from `./examples/` as the **style anchor** alongside any user reference (explicitly stating which image governs style vs. pose/expression).

---

### Stage 3 — Generate Variations in Parallel

- Unless the user requests a single specific image, generate **3 distinct variations in parallel** to give immediate creative range while staying 100% faithful to their stated preferences.
- Vary **one or two deliberate creative axes** across the 3 variants (e.g., 3 hairstyles, or 3 camera angles/shadow compositions, or 3 degrees of expression intensity) while holding format, color mode, gender/aura, and purity rules constant.
- **Tool execution**:
  - In Antigravity: invoke the `image-generator` subagent in parallel (one per variation), specifying exact aspect ratio (`1:1` or `9:16`), reference image paths, and full structured prompt.
  - In other agent environments: call the available native image generation tool/MCP using the same structured prompts.

---

### Stage 4 — Visual QA Gate (Mandatory Before Delivery)

Read and visually inspect **every** generated image (e.g., via `read_file`) before showing results to the user. Check all 6 criteria:

1. **Palette discipline**: If *Pure Monochrome* was chosen, zero accidental color tints or warm sepia casts. If *Single-Color Accent* was chosen, color is strictly confined to the chosen focal point (e.g., iris or slim highlight), never bleeding across skin or background.
2. **Ink & contrast fidelity**: Crisp solid-black fills, expressive hand-drawn manga pen lines, clean white hair-highlight slits, and stark paper-white negative space (or intentional pitch-black for inverted editions) — no muddy grey CGI airbrushing.
3. **Purity compliance**: If the user requested zero accessories / minimalist framing, verify no stray earrings, glasses, necklaces, scars, text, watermarks, or manga panel frames crept in.
4. **Anatomy & gaze**: Sharp, emotionally resonant eyes; natural neck/shoulder alignment; clean ear and jawline contours.
5. **Safe-zone framing**:
   - `1:1 Avatar`: Head and eyes centered cleanly inside the inscribed circular crop safe zone with clear white breathing space above the hair crown (never awkwardly clipping the top of the head; if headroom is already clean and unclipped at ~4–12%, approve without burning extra retries).
   - `9:16 Wallpaper`: Upper ~28–35% of canvas reserved as clean negative space for the lock-screen clock/date; character anchored cleanly in the middle-to-lower two-thirds.
6. **Reference fidelity (Path A)**: Confirm requested elements (pose, expression, or style) actually match the user's reference rather than drifting.

If a variant fails any check, regenerate that specific variant before delivering.

---

### Stage 5 — Present Showcase & Offer Refinement Loop

1. Present all approved variations together clearly:
   - In Antigravity: write a clean user-facing showcase artifact (with a `carousel` block + per-variant details and clickable `file:///` links) so the user can swipe and compare visually, then link the artifact concisely in chat.
   - In other environments: display the images/paths with concise descriptions of each variant's visual emphasis.
2. Offer concrete next-step refinements the user can trigger with one sentence:
   - **Linework & Contrast**: rougher dry-brush ink / cleaner fine pen / inverted black background (黑底反色版).
   - **Color Accent**: add a surgical single-color accent (crimson red / ice blue / deep violet / gold) to the eyes only.
   - **Format Expansion**: turn the user's favorite 1:1 avatar into a matching `9:16` lockscreen phone wallpaper (or vice versa).
   - **Hybrid Remix**: combine Variant A's hairstyle with Variant B's angle or expression.
