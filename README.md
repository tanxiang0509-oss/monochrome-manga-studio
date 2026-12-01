# Monochrome Manga Studio · 黑白漫画角色工坊

> **An open-source AI Agent Skill & Antigravity Plugin** for generating high-contrast minimalist Japanese seinen manga avatars (`1:1`) and lock-screen wallpapers (`9:16`) — driven either by an interactive consultation or by borrowing pose, expression, hairstyle, or ink style from a user's reference image.
>
> **专为 AI Agent 打造的极简高对比黑白日漫角色工坊 Skill / Plugin**：既支持通过快捷问答了解客户审美定制，也支持上传任意参考图借鉴其**姿势、表情、发型或画风**出图，覆盖 **1:1 社交头像** 与 **9:16 手机壁纸**，支持**纯黑白**与**黑白单色点睛**双模式。

---

## ✨ Gallery / 实测样张

### Pure Monochrome Mode · 纯黑白极简模式

| V1 · 利落狼尾 × 冷冽回眸 | V2 · 短发半背头 × 3/4 侧颜光影 | V3 · 长碎发半遮眼 × 微抬下巴近景 |
| :---: | :---: | :---: |
| ![Wolf-Cut Over-the-Shoulder](skills/monochrome-manga-studio/examples/v1-wolfcut-glimpse.jpg) | ![Short Swept-Back 3/4 Profile](skills/monochrome-manga-studio/examples/v2-short-profile.jpg) | ![Half-Covered Eye Chin-Up Frontal](skills/monochrome-manga-studio/examples/v3-long-frontal.jpg) |

### Single-Color Accent Mode · 黑白 + 深红瞳孔点睛模式

| V4 · 飒爽冷感御姐 × 3/4 侧颜 | V5 · 冷艳长发女性 × 微抬下巴近景 | V6 · 清冷厌世少年 × 侧身回眸 |
| :---: | :---: | :---: |
| ![Crimson Eye Aloof Female Profile](skills/monochrome-manga-studio/examples/v4-crimson-female-profile.jpg) | ![Crimson Eye Aloof Female Frontal](skills/monochrome-manga-studio/examples/v5-crimson-female-frontal.jpg) | ![Crimson Eye Cool Youth Glimpse](skills/monochrome-manga-studio/examples/v6-crimson-youth-glimpse.jpg) |

---

## 🎯 Core Features / 核心特性

- **双路径智能接入 (Hybrid Intake Engine)**
  - **参考图驱动 (Reference-Driven)**：上传照片、动漫图或姿势草图，自动识别姿势/表情/发型/画风，1 轮确认“保留什么、改造什么”即可精准转绘为黑白高对比日漫质感。
  - **问答定制 (Questionnaire-Driven)**：无参考图时通过 1–2 轮轻量多选题，快速锁定尺寸、黑白/单色点睛、性别与气场、发型与画面纯净度。
  - **极速直出 (Fast-Track)**：用户一次性写清需求时自动跳过冗长问答，直接出图。
- **双画幅安全区构图 (Format Safe-Zone Geometry)**
  - `1:1` 社交头像：专为微信 / X / Discord / GitHub / B 站 / 小红书方形及内切圆形裁切居中优化。
  - `9:16` 手机壁纸：顶部预留 ~32% 纯白极简负空间，确保锁屏时钟与组件清晰不遮挡。
- **双色彩美学模式 (Dual Monochrome Modes)**
  - **纯黑白高对比 (Pure Monochrome)**：纯粹黑墨、纯白原稿底色与极克制冷灰阴影，零多余杂色。
  - **黑白 + 单色点睛 (Single-Color Accent)**：95% 黑白手绘 + 5% 克制点睛色（深红 / 冰蓝 / 冷紫 / 暗金），默认仅作用于瞳孔或极细高光。
- **并行多版生成 + 强制视觉质检 (Parallel Generation & Visual QA)**
  - 默认并行生成 **3 版不同发型/视角方案** 供横向对比，并在交付前逐张执行 6 项视觉质检（色彩纯度、黑白对比、零多余配饰、五官眼神、裁切安全区与参考图贴合度）。

---

## 📦 Installation / 安装方式

### 1. Google Antigravity (Plugin / 全局一键安装)

将本仓库克隆或安装到 Antigravity 全局插件目录即可在所有对话中自动生效：

```bash
# Option A: Install via Antigravity CLI
agy plugin install https://github.com/tanxiang0509-oss/monochrome-manga-studio

# Option B: Manual clone to global plugins directory
# macOS / Linux:
git clone https://github.com/tanxiang0509-oss/monochrome-manga-studio.git ~/.gemini/config/plugins/monochrome-manga-studio

# Windows (PowerShell):
git clone https://github.com/tanxiang0509-oss/monochrome-manga-studio.git "$HOME\.gemini\config\plugins\monochrome-manga-studio"
```

### 2. Project-Level Installation / 仅在单个项目启用

```bash
# Copy the skill folder into your project's .agents/skills/ directory
cp -r skills/monochrome-manga-studio /path/to/your-project/.agents/skills/
```

### 3. Compatible with Universal Agent Skills (`SKILL.md` Standard)

本仓库遵循开放的 `skills/<skill-name>/SKILL.md` 目录结构，也可直接用于支持 Agent Skills 规范的其他 AI 编程/创作工具（如 Claude Code、Cursor、Gemini CLI 等）：

```bash
npx skills add tanxiang0509-oss/monochrome-manga-studio
```

---

## 💬 Usage Examples / 使用示例

安装后，在对话中直接自然提问即可触发：

- **交互问卷定制**：
  > 「帮我定制一个极简黑白日漫风头像，可以问我几个问题根据我的偏好设计」
- **上传参考图借姿势/表情**：
  > 「参考我发的这张图的回眸姿势和眼神，帮我画三版不同发型的纯黑白冷酷男主头像，不要任何饰品」
- **单色点睛 + 手机壁纸**：
  > 「给我做一张 9:16 黑白漫画风清冷少年手机壁纸，纯白大留白，瞳孔加一抹深红点睛」
- **二次微调**：
  > 「喜欢第二版，帮我把背景改成黑底反色版，再延展一张同款 9:16 锁屏壁纸」

---

## 📁 Repository Structure / 目录结构

```text
monochrome-manga-studio/
├── README.md                                  # Project overview & installation guide
├── LICENSE                                    # MIT License
├── plugin.json                                # Antigravity plugin manifest
└── skills/
    └── monochrome-manga-studio/
        ├── SKILL.md                           # Main skill runbook & 5-stage workflow
        ├── references/
        │   ├── style-dna.md                   # Monochrome seinen ink craft & value rules
        │   ├── prompt-templates.md            # Modular prompts (1:1, 9:16, ref-transfer)
        │   └── intake-questions.md            # Dual-path interactive intake question bank
        └── examples/
            ├── v1-wolfcut-glimpse.jpg         # Pure B&W anchor 1 (Wolf-cut glimpse)
            ├── v2-short-profile.jpg           # Pure B&W anchor 2 (Short hair 3/4 profile)
            ├── v3-long-frontal.jpg            # Pure B&W anchor 3 (Half-covered eye frontal)
            ├── v4-crimson-female-profile.jpg  # Crimson accent anchor 1 (Aloof female profile)
            ├── v5-crimson-female-frontal.jpg  # Crimson accent anchor 2 (Aloof female frontal)
            └── v6-crimson-youth-glimpse.jpg   # Crimson accent anchor 3 (Cool youth glimpse)
```

---

## 📄 License

Released under the [MIT License](./LICENSE) © 2026 [tanxiang0509-oss](https://github.com/tanxiang0509-oss). Feel free to fork, remix, and customize for your own manga aesthetic!
