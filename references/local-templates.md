# Local Templates Reference

## Real Template SVGs — Vorlage_templates/

All templates are 1890×1890 viewBox. They are **overlay SVGs** — put photo/background behind them in Canva, the SVG sits on top providing the logo chip and diagonal triangles.

| File | Accent color | Use for |
|---|---|---|
| `Vorlage_1.svg` (Teal) | `#00707F` | Expertise, neutral posts |
| `Vorlage_2.svg` (Tennis Ball) | `#D4FF4D` | Announcements, news |
| `Vorlage_3.svg` (Frozen Boubble) | `#00DEE0` | Events, community |
| `Vorlage_4.svg` (Midnight Dreams) | `#001F33` | Recruiting, dark/dramatic |
| `Clean.svg` | — (logo only) | Wissen-Carousel, gradient posts |

**Logo chip structure (all templates):**
- Large organic curved white shape (`#FDFDFD`) — bottom-left, from ~y=1505 to y=1890
- Red logo signet inside: 4 paths in `#E5003F` and `#B2003B` — the `<>` diamond symbol
- Two diagonal corner triangles: top-left + bottom-right — in the accent color

**Embedding in custom SVG (e.g. Wissen slides):**
Use `Clean.svg` paths with `transform="scale(0.57143)"` to fit into a 1080×1080 canvas:
```xml
<g transform="scale(0.57143)">
  <!-- Clean.svg paths here — see slides.html for full implementation -->
</g>
```
Scale formula: `target_size ÷ 1890` (e.g. 1080÷1890 = 0.57143)

## Folder Structure

Local templates live at:
```
/Users/halyna/Documents/Lobby-Social Media/local-templates/
├── instagram/
│   ├── feed-square/          ← 1080×1080
│   │   └── template.png
│   ├── feed-portrait/        ← 1080×1350
│   │   └── template.png
│   ├── story/                ← 1080×1920
│   │   └── template.png
│   └── carousel/             ← slide set
│       ├── slide-01.png
│       └── slide-02.png
├── linkedin/
│   ├── post/                 ← 1200×627
│   │   └── template.png
│   └── document/             ← PDF carousel
│       └── template.pdf
├── facebook/
│   └── post/                 ← 1200×630
│       └── template.png
├── twitter/
│   └── post/                 ← 1600×900
│       └── template.png
└── pinterest/
    └── pin/                  ← 1000×1500
        └── template.png
```

---

## Checking for Local Templates

```bash
# Check if local template exists for a platform/format
ls "/Users/halyna/Documents/Lobby-Social Media/local-templates/[platform]/[format]/" 2>/dev/null
```

If directory is empty or doesn't exist → fall back to Canva.

---

## Supported File Types

| Extension | Type | Editable by Claude? | Notes |
|---|---|---|---|
| `.png`, `.jpg` | Static image | No — use as-is | Ready to use as post asset |
| `.svg` | Vector | Partially | Can read/edit XML if simple |
| `.psd` | Photoshop | No | User must edit manually |
| `.mp4`, `.mov` | Video | No | Use as-is or trim |
| `.pdf` | Document | No | Use for LinkedIn carousel |

For non-editable formats (`.psd`, `.mp4`): tell the user the template path and ask them to edit/export it themselves, then save the result to the post folder.

---

## Adding a New Local Template

When the user provides a new template file, save it to the correct location:

```bash
# Example: adding an Instagram feed template
cp /path/to/user-provided-file.png \
   "/Users/halyna/Documents/Lobby-Social Media/local-templates/instagram/feed-square/template.png"
```

Then confirm: "Template saved to `local-templates/instagram/feed-square/template.png`. It will be used automatically for future Instagram feed posts."

---

## When No Template Exists

If neither Canva nor local templates have a match:

1. Tell the user: "No template found for [platform/format]. I'll create a blank design in Canva using the standard [dimensions] preset."
2. Proceed with Canva blank creation (Step 3a in post-workflow.md)
3. After creation, offer: "Would you like to save this as a reusable template for future posts?"
   - If yes → add to `canva-templates.json` as the new template for this platform/format

---

## Carousel / Multi-Slide Posts

For carousel posts with local templates:

```
local-templates/instagram/carousel/
├── slide-01.png   ← hook slide (most important)
├── slide-02.png   ← content slides
├── slide-03.png
└── slide-end.png  ← CTA / follow slide
```

Number all slides. Copy the full set into the post folder's `variants/` subfolder when creating a carousel post.
