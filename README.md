<h1 align="center">Zine Deck Maker</h1>

<p align="center">
  <img src="assets/cover.jpg" alt="Four pages in the K-pop apocalypse ransom-zine style: torn paper, ransom type, lime, blue and red accents">
</p>

<p align="center">
  <strong>Give your agent a topic. Get a 7-8 page zine-style PDF deck.</strong><br>
  An agent skill for Codex, Claude Code, Cursor and ChatGPT. Use any image model.
</p>

## Example Deck

One request, seven pages. The topic was "AI 音乐厂牌" (AI music label), with Chinese copy in 16:9.

![Seven-page example deck about an AI music label](examples/ai-music-label-content-first-preview.jpg)

```text
Use zine-deck-maker. Topic: AI music label. Make 7 pages, 16:9, English, output PDF.
```

## Quick Start

### Codex

Clone into your Codex skills directory:

```bash
git clone https://github.com/VigoZhao/zine-deck-maker.git ~/.codex/skills/zine-deck-maker
```

Restart Codex or start a new session, then use:

```text
使用 $zine-deck-maker，主题：AI 音乐厂牌，做 7 页，16:9，中文文案，输出 PDF。
```

### Claude Code

Clone this repository, open it in a terminal, then copy the adapter into your project:

```bash
mkdir -p .claude/agents .claude/commands
cp adapters/claude-code/agent.md .claude/agents/zine-deck-maker.md
cp adapters/claude-code/command.md .claude/commands/zine-deck-maker.md
```

Then invoke:

```text
Use the zine-deck-maker subagent. Topic: AI 音乐厂牌. Make 7 pages, 16:9, Chinese copy, output PDF.
```

Or:

```text
/zine-deck-maker 主题：AI 音乐厂牌，做 7 页，16:9，中文，输出 PDF
```

<details>
<summary>Cursor</summary>

Copy or reference:

```text
adapters/cursor/rules.md
core/instructions.md
core/style-spec.json
core/style-guide.md
```

Then ask Cursor:

```text
Use zine-deck-maker. Topic: AI 音乐厂牌. Make 7 pages, 16:9, Chinese, output PDF.
```

</details>

<details>
<summary>ChatGPT and other agents</summary>

Use:

```text
adapters/chatgpt/custom-instructions.md
```

or:

```text
adapters/generic/system-prompt.md
```

Attach or reference the `core/` files and `assets/` images as the skill's source of truth.

</details>

## What It Does

- Takes a topic, product, idea, trend, story, or campaign.
- Plans 7-8 pages with one clear point per page.
- Writes short deck-ready Chinese or English copy.
- Generates a PDF-first zine deck with torn paper, crumpled black texture, ransom typography, lime/blue/red accents, and bottom masthead strips.
- Uses content-relevant cutouts on every page: person, product, object, device, interface, receipt, package, scene fragment, map, machine, shelf, or prop.
- Lets users bring their own image model: GPT-image, Midjourney, Flux, SDXL, Ideogram, Firefly, internal models, or manual design tools.
- Falls back to page-by-page image prompts when the current platform cannot generate images directly.
- Avoids unrelated repeated people, clean corporate templates, watermarks, QR codes, copied logos, and exact source names.

## Request Template

```text
Use zine-deck-maker.
Topic: <topic>
Pages: <7 or 8>
Aspect ratio: <9:16 or 16:9>
Language: <Chinese or English>
Output: <PDF, PPTX, or both>
Content depth: <visual-first or content-first>
Image provider: <GPT-image, Midjourney, Flux, SDXL, Ideogram, Firefly, internal model, manual, or unspecified>
```

If you leave fields out, these defaults apply:

- Output: PDF
- Page count: 7-8 pages
- Copy depth: light planning
- Page content: headline, short caption, sticker words, visual direction
- Content-first option: core claim plus 2-3 key points per page
- Style source: `core/style-spec.json`
- Image generation: provider-agnostic; see `core/image-generation.md`

## Bring Your Own Image Model

The example images were made with GPT-image, but it is not required. This skill separates the deck workflow from the image generator.

If your platform has native image generation, use that. If it does not, ask the agent to export one visual prompt per page, then paste those prompts into your chosen image model or design tool.

Supported routes include:

- GPT-image
- Midjourney
- Flux
- Stable Diffusion / SDXL
- Ideogram
- Adobe Firefly
- internal image models
- manual Photoshop, Figma, Canva, or other design workflows

Use this field in your request when you want to specify a provider:

```text
Image provider: Midjourney
```

or:

```text
Image provider: my internal image model
```

If no image provider is available, use:

```text
Use zine-deck-maker. Topic: AI 音乐厂牌. Make 7 pages, 16:9, Chinese. Output page-by-page image prompts and deck layout instructions.
```

## Repository Structure

<details>
<summary>Show files</summary>

```text
zine-deck-maker/
├── SKILL.md                         # Codex-compatible root skill
├── core/
│   ├── skill.yaml                   # platform-neutral metadata
│   ├── instructions.md              # platform-neutral workflow
│   ├── image-generation.md          # bring-your-own image model slot
│   ├── style-spec.json              # machine-readable style rules
│   ├── style-guide.md               # human-readable style guide
│   └── prompt-template.md           # reusable prompt templates
├── adapters/
│   ├── codex/SKILL.md
│   ├── claude-code/agent.md
│   ├── claude-code/command.md
│   ├── cursor/rules.md
│   ├── chatgpt/custom-instructions.md
│   └── generic/system-prompt.md
├── assets/
│   ├── cover.jpg
│   ├── style-contact-sheet.png
│   └── reference images
├── examples/
│   └── ai-music-label-content-first-preview.jpg
└── references/                      # backward-compatible copy of style refs
```

</details>

## More From Vigo Zhao

- [AI Visual Prompt Cookbook](https://github.com/VigoZhao/AI-Visual-Prompt-Cookbook): free JSON style prompts for GPT Image 2 and Nano Banana Pro.
- [Paper Arcade](https://visualos.vigocreativeai.com/): every Cookbook style as an arcade machine you can play.
- [@VigoCreativeAI](https://x.com/VigoCreativeAI) on X.

## License

MIT
