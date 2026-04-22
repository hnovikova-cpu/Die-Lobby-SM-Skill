# Post Creation Workflow — Detailed Steps

This is the core repeatable process for creating one social media post.

---

## Step 1 — Brief

Gather the following. Ask the user if not provided:

| Field | Options / Notes |
|---|---|
| Platform | Instagram / LinkedIn / Facebook / Twitter/X / Pinterest |
| Format | feed / story / reel / carousel / document |
| Topic | Short description of the content |
| Goal | awareness / engagement / conversion / education / community |
| Tone | derive from `brand-kit.json → tone_of_voice` unless user overrides |
| Date | Publication date (default: today) |

Write a `brief.md` file — you'll save it to the post folder in Step 5.

```markdown
# Brief

- **Platform**: [platform]
- **Format**: [format]
- **Dimensions**: [from platform-specs.md]
- **Topic**: [topic]
- **Goal**: [goal]
- **Tone**: [tone]
- **Target audience**: [from brand-kit.json or user input]
- **CTA**: [call to action]
- **Publication date**: [YYYY-MM-DD]
- **Template source**: [determined in Step 2]
```

---

## Step 2 — Template Selection

Run this decision logic:

```
1. Read canva-templates.json
   → look for entry matching { platform, format }
   → if found: use Canva template (go to Step 3a)

2. Check local-templates/[platform]/[format]/
   → if directory exists and contains a file: use local template (go to Step 3b)

3. Fallback: create blank Canva design using preset (go to Step 3a, no template ID)
```

Tell the user which template source was selected and why.

---

## Step 3a — Asset Creation via Canva

Load [canva-api.md](references/canva-api.md) for all API calls.

1. **Check auth**: `curl` GET `/users/me` — if 401, run OAuth flow first
2. **Create design**:
   - With template: `POST /designs` with `asset_id` from `canva-templates.json`
   - Without template: `POST /designs` with `design_type.name` preset
3. **Apply brand**: confirm brand colors and fonts are in the template; if not, note in brief
4. **Get edit URL**: save from response → `design.urls.edit_url`
5. **USER CHECKPOINT**: share edit URL so user can review and adjust in Canva
   - Ask: "Does the design look good? Shall I export it?"
6. **Export**: `POST /designs/{id}/export` with `format: "png"` (or `"mp4"` for video)
7. **Poll export job** until status = `"success"` → get download URL
8. **Download** the file locally to a temp path

---

## Step 3b — Asset Creation from Local Template

Load [local-templates.md](references/local-templates.md) for details.

1. Read the template file from `local-templates/[platform]/[format]/`
2. If it's an editable format (`.psd`, `.svg`): note that user needs to edit manually
3. If it's a static format (`.png`, `.jpg`): use as-is or as a base reference
4. **USER CHECKPOINT**: show the template to the user
   - Ask: "This is the local template I found. Should I use it as-is, or do you want to open it for editing first?"
5. Copy/use the file as the post asset

---

## Step 4 — Caption Generation

Load [content-creation.md](references/content-creation.md) for copy frameworks.

1. Read `brand-kit.json → tone_of_voice`
2. Generate post text:
   - Hook line (grabs attention in first line)
   - Body (value, story, or offer — platform-appropriate length)
   - CTA (call to action)
3. Generate hashtags:
   - Instagram: 5 branded + 10 niche + 10 mid-range + 5 broad (max 30)
   - LinkedIn: 3–5 professional hashtags
   - Twitter/X: 1–2 trending hashtags woven naturally
4. Write alt text for the asset (1 sentence describing the image)
5. **USER CHECKPOINT**: present the caption
   - Ask: "Does this caption work? Any changes before I save it?"
6. Write final version to `caption.md` format (see SKILL.md)

---

## Step 5 — Create Post Folder

```bash
# Folder name format: YYYY-MM-DD_[platform]_[slug]
# slug = topic in max 3 words, lowercase, hyphenated
mkdir -p "/Users/halyna/Documents/Lobby-Social Media/posts/YYYY-MM-DD_[platform]_[slug]"
mkdir -p "/Users/halyna/Documents/Lobby-Social Media/posts/YYYY-MM-DD_[platform]_[slug]/variants"
```

Example: `posts/2026-04-21_instagram_product-launch/`

---

## Step 6 — Save All Files + Export

Save the following into the post folder:

| File | Content |
|---|---|
| `brief.md` | Written in Step 1 |
| `post-layout.html` | Visual layout for review (photo + SVG overlay) |
| `caption.md` | Written in Step 4 |
| `canva-link.txt` | Canva edit URL (Step 3a only) |

### Export Format — USER CHECKPOINT

After saving `post-layout.html`, always ask:

> "Das Layout ist fertig. In welchem Format möchtest du die Exportdatei?
> - **PDF** — direkt in Canva importierbar, bearbeitbar
> - **PNG** — sofort postfertig, keine weitere Bearbeitung nötig
> - **SVG** — vollständig vektorbasiert, für Canva oder Figma
> - **Kein Export** — ich arbeite direkt in Canva (Canva-Brief liegt bereit)"

Then generate the chosen format:

### PDF export — Carousel (multi-page, one slide per page)

For Wissen-Carousel posts with multiple `.slide-wrap` elements, use this script:

```js
// /tmp/export-carousel.js
const puppeteer = require('/tmp/node_modules/puppeteer');
(async () => {
  const htmlPath = 'file:///[absolute-path-to-slides.html]';
  const outPath = '[post-folder]/carousel.pdf';
  const browser = await puppeteer.launch({ headless: true, args: ['--no-sandbox'] });
  const page = await browser.newPage();
  await page.setViewport({ width: 1080, height: 1080, deviceScaleFactor: 1 });
  await page.goto(htmlPath, { waitUntil: 'networkidle0' });
  // Scale all SVGs to 1080×1080 and clean up preview layout
  const slideCount = await page.$$eval('.slide-wrap svg', svgs => {
    svgs.forEach(s => { s.setAttribute('width','1080'); s.setAttribute('height','1080'); });
    return svgs.length;
  });
  await page.evaluate(() => {
    document.body.style.cssText = 'margin:0;padding:0;background:#000;';
    document.querySelector('.grid').style.cssText = 'display:block;';
    document.querySelectorAll('.slide-wrap').forEach(w => {
      w.style.cssText = 'width:1080px;height:1080px;overflow:hidden;display:block;';
    });
    document.querySelectorAll('.label,h1,p').forEach(el => el.remove());
  });
  const slides = await page.$$('.slide-wrap');
  const buffers = [];
  for (const slide of slides) {
    const box = await slide.boundingBox();
    buffers.push(await page.screenshot({ clip: { x: box.x, y: box.y, width: 1080, height: 1080 }, type: 'png' }));
  }
  await browser.close();
  const pagesHtml = buffers.map(buf =>
    `<div style="width:1080px;height:1080px;page-break-after:always;overflow:hidden;">
      <img src="data:image/png;base64,${buf.toString('base64')}" style="width:1080px;height:1080px;display:block;"/></div>`
  ).join('');
  const browser2 = await puppeteer.launch({ headless: true, args: ['--no-sandbox'] });
  const p = await browser2.newPage();
  await p.setViewport({ width: 1080, height: 1080, deviceScaleFactor: 1 });
  await p.setContent(`<!DOCTYPE html><html><head><style>@page{size:1080px 1080px;margin:0;}*{margin:0;padding:0;}body{background:#000;}</style></head><body>${pagesHtml}</body></html>`, { waitUntil: 'networkidle0' });
  await p.pdf({ path: outPath, width: '1080px', height: '1080px', printBackground: true, margin: { top:0, bottom:0, left:0, right:0 } });
  await browser2.close();
  console.log(`✓ ${slideCount}-page PDF → ${outPath}`);
})();
```

```bash
node /tmp/export-carousel.js
```

### PDF export — Single image, use Puppeteer (pixel-perfect, no black areas)

Chrome's `--print-to-pdf` has DPI/page-size issues. Always use Puppeteer for PDF:

```bash
# Install once if not present
cd /tmp && npm install puppeteer --save-quiet
```

```js
// /tmp/export-post.js — edit paths before running
const puppeteer = require('/tmp/node_modules/puppeteer');
(async () => {
  const browser = await puppeteer.launch({ headless: true, args: ['--no-sandbox'] });
  const page = await browser.newPage();
  await page.setViewport({ width: 1080, height: 1080, deviceScaleFactor: 1 });
  await page.goto('file:///[absolute-path-to-post-layout.html]', { waitUntil: 'networkidle0' });
  await page.pdf({
    path: '[post-folder]/post.pdf',
    width: '1080px',
    height: '1080px',
    printBackground: true,
    margin: { top: 0, bottom: 0, left: 0, right: 0 }
  });
  await browser.close();
})();
```

```bash
node /tmp/export-post.js
```

### PNG export — Chrome headless (fast, always correct)

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new \
  --screenshot='[post-folder]/post.png' \
  --window-size=1080,1080 --hide-scrollbars --disable-gpu \
  "file://[absolute-path-to-post-layout.html]"
```

### post-layout.html rules (apply to every post)
- `@page { size: 1080px 1080px; margin: 0; }` always in `<style>`
- `html, body { width: 1080px; height: 1080px; overflow: hidden; background: #000; }` — no padding, no flex, no extra divs
- No labels, no notes, no text outside the canvas div
- Canvas div is the only child of `<body>`

Save the exported file(s) into the post folder alongside the other files.

### Re-export rule
When regenerating an existing post (design change, text update, corner fix, etc.) — always overwrite the existing PDF/PNG in place. Do NOT create new files with suffixes like `-v2`, `-fixed`, `-new`. One post folder = one canonical export file.

```bash
# Example saves
cp /tmp/canva-export.png "posts/2026-04-21_instagram_product-launch/asset.png"
# Write brief.md and caption.md using Write tool
# Write canva-link.txt: echo "https://www.canva.com/design/DAF.../edit" > canva-link.txt
```

Update `canva-templates.json` if a new Canva design was created:
```json
{
  "platform": "instagram",
  "format": "feed-square",
  "design_id": "DAF...",
  "edit_url": "https://www.canva.com/design/DAF.../edit",
  "title": "[topic]",
  "created": "YYYY-MM-DD",
  "post_folder": "posts/2026-04-21_instagram_product-launch/"
}
```

---

## Step 7 — Log to Calendar

Append to `/Users/halyna/Documents/Lobby-Social Media/content-calendar.md`:

```markdown
| YYYY-MM-DD | Instagram | Feed (1:1) | Product Launch | designed | DAF... | posts/2026-04-21_instagram_product-launch/ |
```

---

## Summary Output to User

After completing all steps, show:

```
Post created successfully.

Platform:   Instagram Feed (1080×1080)
Topic:      Product Launch
Folder:     posts/2026-04-21_instagram_product-launch/
  ├── brief.md
  ├── asset.png
  ├── caption.md
  └── canva-link.txt

Canva edit: https://www.canva.com/design/DAF.../edit
Status:     logged to content-calendar.md
```
