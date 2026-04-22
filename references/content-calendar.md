# Content Calendar Reference

## Calendar File Format

The content calendar lives at `/Users/halyna/Documents/Lobby-Social Media/content-calendar.md`.

### Structure
```markdown
# Content Calendar

## [Month Year]

| Date | Platform | Format | Topic/Pillar | Status | Canva ID | Notes |
|---|---|---|---|---|---|---|
| 2026-04-21 | Instagram | Feed (1:1) | Education | planned | — | Tips post |
| 2026-04-22 | LinkedIn | Single image | Promotion | designed | DAF123 | Product launch |
| 2026-04-23 | Instagram | Story | Engagement | published | DAF456 | Poll |
```

### Status values
- `idea` — just an idea, not yet developed
- `planned` — topic and date confirmed, no design yet
- `drafted` — copy written, no design yet
- `designed` — Canva design created (Canva ID filled)
- `approved` — ready to publish
- `scheduled` — queued in scheduling tool
- `published` — live
- `archived` — removed or expired

---

## Weekly Planning Workflow

Run this when user asks to "plan the week" or "fill the calendar":

1. Read current `content-calendar.md` — note gaps and upcoming dates
2. Check `brand-kit.json` for any campaigns or events in the pipeline
3. Suggest a 7-day content mix across platforms, using content pillars:
   - Mon: Education (tips, how-to)
   - Tue: Promotion or product
   - Wed: Engagement (question, poll, UGC)
   - Thu: Behind the scenes or team
   - Fri: Inspiration or community
   - Sat/Sun: Lighter content or repurpose top performers
4. **USER CHECKPOINT**: confirm the schedule
5. Write confirmed plan to `content-calendar.md`
6. Offer to create Canva designs for the week

---

## Monthly Review Workflow

Run when user asks to "review last month" or "check performance":

1. Read `post-history.md` for published posts
2. Group by platform and pillar
3. Identify top performers (user provides metrics or notes them manually)
4. Suggest what content types to double down on
5. Carry insights into next month's plan
6. Write summary to bottom of `post-history.md`

---

## Post History Log Format

File: `/Users/halyna/Documents/Lobby-Social Media/post-history.md`

```markdown
# Post History

## 2026-04-20
- **Platform**: Instagram Feed
- **Canva ID**: DAF789
- **Caption**: "5 tips for..."
- **Published**: 10:00 CET
- **Performance notes**: 847 likes, 34 comments, 12 saves — high saves, educational content works
```

---

## Best Posting Times (general guidelines — adjust per analytics)

| Platform | Best days | Best times (CET) |
|---|---|---|
| Instagram | Tue, Wed, Thu | 09:00, 12:00, 18:00 |
| LinkedIn | Tue, Wed, Thu | 08:00, 12:00, 17:00 |
| Facebook | Wed, Thu, Fri | 09:00, 13:00, 19:00 |
| Twitter/X | Mon–Fri | 08:00, 12:00, 17:00, 20:00 |
| Pinterest | Sat, Sun | 14:00–16:00 |

---

## Repurposing Matrix

Maximize content by adapting across formats:

| Original | Repurpose as |
|---|---|
| LinkedIn long-form post | Instagram carousel (one point per slide) |
| Instagram carousel | Pinterest infographic |
| Instagram Reel | Twitter/X video clip |
| Blog post | LinkedIn document / PDF carousel |
| Customer testimonial | Instagram Story quote card + LinkedIn text post |
| Product photo | Instagram Feed + Pinterest pin + Facebook post |
