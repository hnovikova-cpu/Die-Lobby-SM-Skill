---
name: social-media
description: "Social media content creation skill with Canva and local template support. Use when the user says: 'create a post', 'erstelle einen Beitrag', 'design for Instagram/LinkedIn/Facebook/Twitter', 'make a social media graphic', 'generate content for [platform]', 'create a story', 'build a carousel', 'schedule content', 'plan the week', 'erstelle Social-Media-Inhalt', 'neuer Post', or 'export to Canva'. Orchestrates a single end-to-end workflow: template selection → asset creation → caption generation → folder creation → file storage."
disable-model-invocation: false
---

# social-media — Social Media Content Skill

This skill automates the complete creation of a single social media post in one repeatable workflow:

**Template selection → Asset creation → Caption generation → Folder + file storage**

Every post gets its own folder with all assets, captions, and metadata neatly organized.

---

## Knowledge Base

All persistent state lives in `/Users/halyna/Documents/Lobby-Social Media/`:

| Path | Contains |
|---|---|
| `brand-kit.json` | Brand colors, fonts, logos, tone of voice — source of truth |
| `canva-templates.json` | Canva template IDs indexed by platform + format |
| `local-templates/` | Local template files organized by platform + format |
| `posts/` | **One subfolder per post** — all assets and captions |
| `content-calendar.md` | Post schedule across platforms |
| `post-history.md` | Published post log with performance notes |

**Always read `brand-kit.json` and the relevant template index at the start** before creating anything.

---

## Post-Typen

| Typ | Format | Vorlage | Trigger-Worte |
|---|---|---|---|
| **Wissen-Carousel** | 3–6 SVG-Slides, Gradient-BG | Clean.svg (Logo only) | "Wissen", "Carousel", "Erkläre", "Tipp" |
| **Photo-Post** | Collage oder Einzelfoto, Canva-Brief | Vorlage_1–4 (Overlay) | "Foto", "Event", "Collage", "war dabei", "Rückblick" |
| **Video** | Canva-Composition | Vorlage_1–4 | "Video", "Reel", "Animation" |

Load the matching reference file based on post type before starting any work.

---

## Core Workflow — "Create Post"

This is the single entry point for all post creation. Load [post-workflow.md](references/post-workflow.md) for the detailed steps.

```
Step 1 — BRIEF      Gather: platform, format, topic, goal, tone
Step 2 — TEMPLATE   Select from Canva or local-templates/
Step 3 — ASSET      Generate image/video via Canva API or local process
Step 4 — CAPTION    Write platform-optimized text + hashtags
Step 5 — FOLDER     Create posts/YYYY-MM-DD_[platform]_[slug]/
Step 6 — SAVE       Write all files into the post folder
Step 7 — LOG        Append entry to content-calendar.md
```

**USER CHECKPOINT** happens between Step 3 and Step 4 (review the design) and optionally after Step 4 (review the caption).

---

## Template Sources

Two sources are supported — always check both before falling back to blank:

### 1. Canva Templates (preferred)
Load [canva-api.md](references/canva-api.md) for all API calls.

- Index: `canva-templates.json` — maps `platform/format` → Canva design ID
- Auth: requires `CANVA_ACCESS_TOKEN` (guide user through OAuth if missing)
- Base URL: `https://api.canva.com/rest/v1`

### 2. Local Templates
Load [local-templates.md](references/local-templates.md) for local file handling.

- Location: `local-templates/[platform]/[format]/template.[ext]`
- Use when Canva is unavailable or user prefers local files
- Supported formats: `.png`, `.jpg`, `.psd`, `.svg`, `.mp4`

**Decision rule:**
1. If `canva-templates.json` has an entry for the requested platform/format → use Canva
2. Else if `local-templates/[platform]/[format]/` exists → use local
3. Else → create from blank in Canva (standard preset dimensions)

---

## Post Folder Structure

Every post gets its own folder under `posts/`:

```
posts/
└── YYYY-MM-DD_[platform]_[slug]/
    ├── brief.md          ← topic, goal, tone, template used
    ├── asset.[png|mp4]   ← exported design file
    ├── caption.md        ← final post text + hashtags
    ├── canva-link.txt    ← Canva edit URL (if Canva was used)
    └── variants/         ← optional: A/B versions or resizes
```

**Folder naming:**
- `slug` = topic condensed to max 3 words, lowercase, hyphenated
- Example: `2026-04-21_instagram_product-launch`
- Example: `2026-04-22_linkedin_team-event`

---

## Platform Specs Quick Reference

| Platform | Format | Dimensions |
|---|---|---|
| Instagram Feed | Square | 1080×1080 |
| Instagram Feed | Portrait | 1080×1350 |
| Instagram Story / Reel | Vertical | 1080×1920 |
| LinkedIn Post | Landscape | 1200×627 |
| LinkedIn Document | PDF slides | 1:1 or 4:3 |
| Facebook Post | Landscape | 1200×630 |
| Twitter/X | Landscape | 1600×900 |
| Pinterest | Vertical | 1000×1500 |

Full specs with safe zones, file limits, and caption limits: [platform-specs.md](references/platform-specs.md)

---

## Caption Generation

Load [content-creation.md](references/content-creation.md) for copy frameworks, hashtag strategy, and tone mapping.

**Always read `brand-kit.json` → `tone_of_voice`** before generating copy.

Output format for `caption.md`:
```markdown
# Caption — [Platform] — [Date]

## Post Text
[Full caption text]

## Hashtags
[hashtag list]

## Alt Text
[image description for accessibility]

## Internal Notes
Template used: [Canva ID or local path]
Goal: [awareness / engagement / conversion]
```

---

## Content Calendar

Load [content-calendar.md](references/content-calendar.md) for weekly/monthly planning workflows.

After every post is created, append a row to `content-calendar.md`:

```
| YYYY-MM-DD | Platform | Format | Topic | designed | [CanvaID or local] | posts/[folder]/ |
```

---

## Visual Style Reference

Load [design-examples.md](references/design-examples.md) **before every design brief or Canva creation**.

Key patterns from real Lobby posts:
- Logo-Chip (Bildmarke auf weißem Chip) **immer unten links**
- Headline: max. 2 Zeilen, fett, zentriert — kurz und kraftvoll
- Hintergrund bestimmt alle anderen Farben (Tennis Ball → Midnight-Dreams-Text; Midnight Dreams → Tennis-Ball-Headline)
- Diagonale Farbdreiecke als Gestaltungsmittel — nie reine Rechteckflächen
- Max. 3 dominante Farben pro Post
- CTA-Button: Neon Romance, stark abgerundet, weißer Text
- `www.die-lobby.de` sichtbar bei Recruiting- und Service-Posts

---

## Critical Rules (always apply)

- **Read `brand-kit.json` first** — never invent colors, fonts, or tone
- **One folder per post** — always create before saving any file
- **Template first, blank last** — always check Canva index and local-templates/ before creating from scratch
- **Checkpoint before exporting** — show user the design before finalizing
- **Save `canva-link.txt`** whenever a Canva design is created — the team needs the edit URL
- **Log every post** to `content-calendar.md` immediately after creation
- **Platform specs before designing** — always verify dimensions and limits first
