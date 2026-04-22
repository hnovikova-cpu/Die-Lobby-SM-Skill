# Die Lobby — Social Media Skill for Claude Code

A Claude Code skill that automates social media content creation end-to-end:
**photo analysis → layout selection → HTML preview → PDF export → caption generation → file storage**

---

## What it does

- Analyses photos and suggests the best collage layout
- Generates a `preview.html` with all layout variants for review
- Exports pixel-perfect PDFs (single image or multi-page carousel) via Puppeteer
- Writes German-language captions with hashtags and alt text
- Organises every post in its own folder with all assets

### Supported post types
| Type | Output |
|---|---|
| **Photo-post** | Single image or collage (Layout A/B/D) with SVG overlay → PDF |
| **Wissen-Carousel** | 3–6 slides, gradient background → multi-page PDF |
| **Video** | Canva brief (composition in Canva) |

---

## Requirements

- [Claude Code](https://claude.ai/code) installed
- Node.js (for Puppeteer PDF export)
- macOS with Google Chrome installed at `/Applications/Google Chrome.app`

---

## Installation

### 1 — Copy skill files

```bash
cp -r skill/ ~/.claude/skills/social-media/
```

### 2 — Set up knowledge base

Create a folder anywhere on your machine, e.g.:
```
~/Documents/[YourProject]-Social-Media/
```

Add the following files (not included — brand-specific):
```
[knowledge-base]/
├── brand-kit.json          ← brand colors, fonts, tone of voice
├── Vorlage_templates/      ← SVG overlay templates
│   ├── Vorlage_1.svg       ← Teal variant
│   ├── Vorlage_2.svg       ← Tennis Ball variant
│   ├── Vorlage_3.svg       ← Frozen Boubble variant
│   ├── Vorlage_4.svg       ← Midnight Dreams variant
│   └── Clean.svg           ← Logo chip only (for carousels)
├── posts/                  ← created automatically
└── content-calendar.md     ← created automatically
```

### 3 — Update paths in SKILL.md

Open `~/.claude/skills/social-media/SKILL.md` and update the knowledge base path to match your folder.

### 4 — Install Puppeteer (for PDF export)

```bash
cd /tmp && npm install puppeteer
```

---

## Usage

Start Claude Code in your project folder and type:

```
Erstelle einen Post aus dem Ordner [Ordnername]
Neuer Instagram-Post über [Thema]
Erstelle ein Wissen-Carousel über [Thema]
Create a post about [topic]
```

Claude will ask what output you need (single image / collage / carousel) and guide you through the rest.

---

## Post folder structure

Every post gets its own folder:
```
posts/YYYY-MM-DD_[platform]_[slug]/
├── brief.md
├── caption.md
├── preview.html        ← collage variants for review
├── post-layout-*.html  ← full-size layouts
└── post-*.pdf          ← export-ready files
```

---

## Brand kit format

`brand-kit.json` should contain at minimum:
```json
{
  "colors": { "primary": "#...", ... },
  "typography": { "heading": "...", "body": "..." },
  "tone_of_voice": {
    "language": "de-DE",
    "style": "...",
    "dos": [],
    "donts": []
  }
}
```
