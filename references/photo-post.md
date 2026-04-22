# Photo-Post Reference — Die Lobby

Photo-posts zeigen echte Events, Menschen und Momente. Die Bilder tragen die Geschichte — kein Text auf dem Bild, nur Caption.

---

## Workflow

```
Step 0 — Output-Format        User fragen: Ein Bild / Collage / Carousel
Step 1 — Fotos analysieren    Alle Input-Fotos lesen, Event verstehen
Step 2 — Fotos auswählen      Beste 2–4 Fotos wählen, Layout bestimmen
Step 3 — Vorlage wählen       Farbe passend zu Event + Fotopalette
Step 4 — HTML generieren      post-layout.html oder preview.html (bei Collage)
Step 5 — Export-Auswahl       User fragen welche Variante(n) exportieren
Step 6 — Caption schreiben    Post-Text + Hashtags auf Deutsch
Step 7 — Ablage               Ordner anlegen, alle Dateien speichern
```

---

## Step 0 — Output-Format Checkpoint

**Immer zuerst fragen**, bevor Fotos analysiert werden — in dieser Reihenfolge:

### Frage 1 — Format
> "Ich habe die Fotos erhalten. Was soll das Ergebnis sein?
> - **Ein Bild** — ein starkes Einzelfoto mit Vorlage-Overlay (Layout C)
> - **Collage** — 2–4 Fotos zusammengestellt (Layout A, B oder D)
> - **Carousel** — mehrere Slides (Wissen-Format mit Gradient-Hintergrund)"

### Frage 2 — Thema & Caption-Info
> "Damit ich auch den Post-Text schreiben kann:
> - Was ist das **Thema / der Anlass** des Posts? (z.B. Workshop, Zertifikat, Event-Einladung, Branchennews)
> - Gibt es **Namen, Daten oder Links**, die in den Text sollen?
> - **Ton:** eher fachlich (Branchenthema, Dienstleistung) oder persönlich (Glückwunsch, Event-Einladung)?"

Diese Infos werden in Step 6 für die Caption verwendet.

Dann je nach Format-Antwort:

| Antwort | Nächster Schritt |
|---|---|
| Ein Bild | → Step 1–3 normal, dann `post-layout.html` + single-page PDF |
| Collage | → Step 1–3 normal, dann `preview.html` mit allen Varianten (siehe unten) |
| Carousel | → Wissen-Workflow: `slides.html` + Puppeteer multi-page PDF |

---

## Collage — Preview Flow

Bei Collage werden **alle anwendbaren Layout-Varianten** in einer `preview.html` gezeigt, bevor exportiert wird.

### 1. preview.html generieren
- Zeigt alle passenden Layouts (A, B, D) nebeneinander bei 540×540px (halbe Größe)
- Jede Variante mit Label: "Layout A", "Layout B", "Layout D"
- Vorlage-Overlay auf jeder Variante
- Kein Text auf dem Bild

### 2. User fragen welche Variante exportieren

> "Hier sind alle Layout-Varianten. Welche soll ich als PDF exportieren?
> - **Layout A** — Person groß links + 2 klein rechts
> - **Layout B** — 2×2 Grid
> - **Layout D** — Panorama links + 2 Details rechts
> - **Alle** — alle Varianten als separate PDFs"

### 3. Export je nach Antwort

- **Einzelne Variante** → `post-layout.html` für dieses Layout + `post.pdf`
- **Alle** → je ein `post-layout-A.html`, `post-layout-B.html`, `post-layout-D.html` + je ein PDF (`post-A.pdf`, `post-B.pdf`, `post-D.pdf`) im selben Post-Ordner

---

## Step 1 — Fotos analysieren

Beim Lesen der Input-Fotos folgende Fragen beantworten:
- Was ist das Event? (Workshop, Zertifikat, Team-Event, Messe, …)
- Gibt es eine Hauptperson oder ist es ein Atmosphären-Post?
- Welche Farbstimmung haben die Fotos? (warm/kalt, hell/dunkel, bunt/neutral)
- Welche Fotos erzählen die Geschichte am besten?

---

## Step 2 — Foto-Auswahl & Layout

### Layout A — "Person + Kontext" (1 groß + 2 klein)
```
┌──────────────┬────────┐
│              │   2    │
│      1       ├────────┤
│  (Portrait)  │   3    │
└──────────────┴────────┘
```
- Linkes Foto: Hauptperson (Portrait, ~60% Breite)
- Rechts oben: Kontext-Foto (Raum, Screen, Event-Atmosphäre)
- Rechts unten: Detail-Foto (Namensschild, Zertifikat, Material)
- **Wann:** Es gibt eine klar erkennbare Hauptperson (Auszeichnung, Zertifikat, Vorstellung)

### Layout B — "Event-Atmosphäre" (2×2 Grid)
```
┌────────┬────────┐
│   1    │   2    │
├────────┼────────┤
│   3    │   4    │
└────────┴────────┘
```
- Vier gleichwertige Fotos
- Mix aus: Raum-Atmosphäre, Detailaufnahmen, Personen, Material
- **Wann:** Das Event selbst ist die Story (Seminar, Workshop, Team-Treffen)

### Layout C — "Single Photo"
- Ein starkes Einzelfoto, das alleine trägt
- Vorlage-SVG als Overlay
- **Wann:** Ein Foto ist so stark, dass es keine Ergänzung braucht

### Layout D — "Panorama + Details" (1 hoch links + 2 rechts)
```
┌──────────────┬────────┐
│              │   2    │
│      1       ├────────┤
│  (Hoch)      │   3    │
└──────────────┴────────┘
```
- Linkes Foto: Übersicht/Atmosphäre, Hochformat (~60% Breite)
- Rechts oben: Detail-Perspektive 1
- Rechts unten: Detail-Perspektive 2
- **Wann:** Event hat eine starke Gesamtperspektive + interessante Details (Objekte, Materialien, Ergebnisse)

---

## Step 3 — Vorlage-Auswahl

**Grundregel:** Farbe passend zu Event-Stimmung UND Farbpalette der Fotos.  
Kein starres System — Urteil basiert auf Kontext.

| Stimmung / Event-Typ | Empfohlene Vorlage | Farbe |
|---|---|---|
| Feierlich, ernst (IHK, Zertifikat, Abschluss) | Vorlage_1 oder Vorlage_4 | Teal `#007080` oder Midnight Dreams `#001F33` |
| Lebendig, offen, modern | Vorlage_2 | Tennis Ball `#D4FF4D` |
| Frisch, kommunikativ, Teamthemen | Vorlage_3 | Frozen Boubble `#00DEE0` |
| Recruiting, mutig, dynamisch | Vorlage_4 | Midnight Dreams `#001F33` |

**Faustregel:** Bei ernsten/formellen Events → blaue Töne (Teal oder Midnight Dreams).  
Bei lockeren/offenen Events → Tennis Ball oder Frozen Boubble.

**Immer fragen:** Harmoniert die Vorlage-Farbe mit den Fotos? Wenn die Fotos sehr warm/bunt sind → eher neutrale Vorlage. Wenn die Fotos kühl/hell sind → warme Vorlage als Kontrast möglich.

**USER CHECKPOINT:** Vorlage-Auswahl immer bestätigen lassen, bevor der Canva-Brief geschrieben wird.

---

## Step 4 — Canva-Brief

Da die Collage in Canva zusammengebaut wird, liefert Claude einen klaren Step-by-Step Brief.

### Canva-Brief Format

```markdown
## Canva-Brief — [Event-Name] — [Datum]

**Canvas:** 1080×1080 px, weißer Hintergrund

**Fotos (in dieser Reihenfolge platzieren):**
1. [Dateiname] → [Position: links groß / oben links / unten rechts / …]
2. [Dateiname] → [Position]
3. [Dateiname] → [Position]
(optional 4.)

**Layout:** [A: 1 groß + 2 klein / B: 2×2 Grid / C: Einzelfoto]

**Abstände:** Kleiner weißer Spalt zwischen den Fotos (ca. 8–12px) — sauber und klar

**Vorlage-Overlay (oberste Ebene):**
→ [Vorlage_X.svg] oben drauf platzieren (volle Canvas-Größe, 1890×1890 skaliert auf 1080×1080)
→ Sicherstellen: Logo-Chip unten links sichtbar, Dreiecke in den Ecken sichtbar

**Kein Text auf dem Bild.**
```

---

## Step 5 — Caption schreiben

**Stilreferenz:** Immer `references/caption-style.md` lesen — dort sind echte Beispiel-Posts und alle Regeln.

### Ton-Entscheidung (aus Step 0 Antworten)

| Anlass | Anrede | Ton |
|---|---|---|
| News / Branchenthema / Dienstleistung | Sie | Fachlich, sachlich, kompetent |
| Glückwunsch / Achievement / Azubi | du (Person), wir (Lobby) | Warm, persönlich |
| Event / Einladung / Community | ihr | Einladend, offen, locker |
| Recruiting | Sie oder du | Mutig, direkt |

### Struktur
```
[Hook — 1 Satz, Kern direkt: Datum+Fakt / Name+Leistung / Event-Name]

[Kontext — 1–2 Absätze: Warum relevant? Was bedeutet es?]

[Details — optional: Bullet-Liste bei Fakten/Anforderungen ODER Ort/Zeit bei Events]

[Abschluss — Würdigung, Fazit oder Ausblick]

[CTA — nur wenn Aktion erwartet: Anmeldung, Kontakt. Bei Glückwunsch-Posts: kein CTA]

[Hashtags]
```

### Regeln
- Direkt starten — kein "Wir freuen uns bekannt zu geben..."
- Namen nennen wenn möglich
- Max. 3–4 Emojis — bedeutungstragend, nicht dekorativ
- Länge: 150–250 Wörter

### Hashtag-Strategie — LinkedIn
- Format: `Hashtag#tag` (LinkedIn-spezifisch)
- **3–6 Tags** — nicht mehr
- Mix: 1–2 Branded (`Hashtag#dielobby`), 2–3 Themen-Tags, 1 Regional wenn relevant

---

## Step 6 — Ablage

```
posts/YYYY-MM-DD_[platform]_[event-slug]/
├── brief.md           ← Event-Kontext, gewählte Fotos, Layout-Entscheidung
├── canva-brief.md     ← Canva-Anleitung (Step 4)
├── caption.md         ← Post-Text + Hashtags
└── input-photos/      ← Symlink oder Kopie der ausgewählten Input-Fotos
```

---

## Gelernt aus Beispielen

### Beispiel-Set 1 — IHK Seminar (Examples/Photo-post-example/)

- **Output 1:** Layout A — Samuel Dorfner mit IHK-Zertifikat (groß links) + Seminar-Screen (oben rechts) + Namensschild (unten rechts) → Tennis Ball Vorlage
- **Output 2:** Layout B — 4 Fotos des Seminars (Screen, Notizen, Raum, Namensschild) → Tennis Ball Vorlage
- Beide mit Tennis Ball — trotz formellen IHK-Events. User wählt je nach Foto-Stimmung.

### Beispiel-Set 2 — LEGO Serious Play / Agile Heroes (Examples/Photo-post-examples-2/)

Input: 14 Fotos + 1 PDF (SimoneStreibl.pdf) — lebendiges, kreatives Training-Event
Output: 6 Varianten, alle mit **Vorlage_3 (Frozen Boubble #00DEE0)** — passt zur spielerischen, farbenfrohen Atmosphäre

| Output | Layout | Fotos |
|---|---|---|
| Frozen Boubble.png | C (Single) | Zwei Personen vor "Be agile. Be successful." Banner |
| Frozen Boubble_correct.png | A (1+2) | Buch (oben links) + Screen (rechts groß) + LEGO-Objekte (unten links) |
| Frozen Boubble (2).png | C (Single) | Frau mit LEGO-Kreation am Tisch, lächelnd |
| Frozen Boubble (3).png | A (1+2) | Zwei Personen am Banner (links groß) + LEGO-Tisch-Übersicht (rechts) |
| Frozen Boubble (4).png | D (1+2 rechts) | LEGO-Übersicht (links hoch) + LEGO-Detail (oben rechts) + Haftnotizen mit LEGO (unten rechts) |
| Frozen Boubble Kopie.png | D (1+2 rechts) | Leichte Variation von (4) |

**Neue Erkenntnisse:**
- **Layout D** — 1 großes Foto links (Hochformat, ~60% Breite) + 2 Fotos rechts übereinander: für Events mit einer starken Gesamt-Perspektive + Details
- **Iterationsprozess**: Mehrere Varianten aus denselben Input-Fotos — "Kopie" und "_correct" Suffixe zeigen aktives Ausprobieren
- **Vorlage nach Event-Energie**: Kreatives/spielerisches Event → Frozen Boubble. Formal/IHK → Tennis Ball (auch wenn Stimmung gemischt ist)
- **PDF als Input**: SimoneStreibl.pdf war vermutlich ein Zertifikat/Dokument — kann als Foto-Ersatz für Details dienen

### Übergreifende Regeln (beide Sets)

- **Kein Text auf dem Bild** — die Vorlage-SVG ist das einzige Grafik-Element
- **Weißer Spalt** zwischen Collage-Fotos (~8–12px) — sauber, nicht bündig
- **Fotos füllen ihre Zelle vollständig** (object-fit: cover Prinzip) — kein Letterboxing
- **Mehrere Varianten sind normal** — verschiedene Foto-Kombinationen ausprobieren, bis die beste gefunden ist
