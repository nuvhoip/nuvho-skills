---
name: nuvho-brand
version: 2.0.0
description: Official Nuvho Pty Ltd brand guidelines — colours, typography, logo usage, tone of voice, spacing, UI components, and document templates. Use whenever creating files, documents, presentations, artifacts, or any output for Nuvho Pty Ltd.
---

# Nuvho Brand Guidelines Skill

Use this skill whenever creating any visual output, document, presentation, email, artifact, or UI component for Nuvho Pty Ltd. This ensures all outputs are consistent with the official Nuvho Brand Style Guide 2026.

## When to trigger this skill

- Building HTML artifacts, dashboards, or UI components for Nuvho
- Creating presentations, Word docs, or PDFs on behalf of Nuvho
- Designing email templates or EDMs
- Building client-facing collateral or proposals
- Creating social media templates or marketing assets
- Any task where the user says "use Nuvho branding", "Nuvho style", or "make it on-brand"

---

## 1. Logo

The 2026 logo is a rebrand featuring a **circular hotel-bed icon** alongside the **"nuvho" wordmark** and **"SMART HOTELIERS" tagline**.

### Logo anatomy

- **Icon mark:** Circle containing a stylised hotel bed / H symbol in **Iron Grey `#414B4C`**
- **Wordmark:** "nuvho" in a rounded sans-serif (Comfortaa) in **Blue Slate `#28687F`**
- **Tagline:** "SMART HOTELIERS" in spaced capitals in **Iron Grey `#414B4C`**

### Available logo files (local PNG folder)

| File | Description |
|------|-------------|
| `PNG/Nuvho Logo 2026_Full Colour.png` | Primary logo — icon + wordmark + tagline, full colour |
| `PNG/Nuvho Logo 2026_White.png` | Full logo reversed white — use on dark/teal backgrounds |
| `PNG/Nuvho Logo 2026_Icon - Full Colour.png` | Icon mark only — full colour (Iron Grey circle) |
| `PNG/Nuvho Logo 2026_Icon - White.png` | Icon mark only — white version |

> **Path note:** PNG files live in `PNG/` relative to the skill directory. When embedding in generated files, reference as `skills/nuvho-brand/PNG/<filename>` or copy to the output folder.

### Approved logo placements

| Context | Logo variant | Background |
|---------|-------------|------------|
| On white / light backgrounds | Full Colour | White / Off-white / Platinum |
| On dark teal headers/covers | White | Blue Slate `#28687F` |
| On mid-teal backgrounds | White | Tropical Teal `#80B9BF` |
| Favicon / small icon | Icon - Full Colour | White background |
| Dark UI chrome / footer | Icon - White | Charcoal / dark backgrounds |

### Logo rules

**Do:**
- Use official PNGs from the `PNG/` folder
- Always use the wordmark + icon combination unless very constrained spaces (then icon only is permitted)
- Maintain clear space: minimum clearance = `x` where `x` = 1/6 of logo height; maintain 2x on sides, 4x above and below tagline
- Scale proportionally at all times

**Don't:**
- Recreate the logo in a different font or tool
- Recolour, stretch, rotate, or add effects
- Use on busy/patterned backgrounds with insufficient contrast
- Separate the wordmark from the icon (except icon-only approved use)

---

## 2. Colour Palette

Sourced from **Nuvho Brand Style Guide 2026 — Draft 1**.

### Primary colours

| Name | HEX | CMYK | Description / Usage |
|------|-----|------|---------------------|
| Blue Slate | `#28687F` | 69, 18, 0, 50 | Primary — headers, nav, primary buttons, headings |
| Steel Blue | `#6BA1BF` | 44, 16, 0, 25 | Secondary — links, labels, supporting UI |
| Tropical Teal | `#80B9BF` | 33, 3, 0, 25 | Highlight — backgrounds, badges, decorative elements |
| Iron Grey | `#414B4C` | 14, 1, 0, 70 | Text — body copy, headings on light backgrounds |
| Platinum | `#E9EAEC` | 1, 1, 0, 7 | Neutral — page/card backgrounds, surface colour |

### Secondary (accent) colours

| Name | HEX | Usage |
|------|-----|-------|
| Tuscan Sun | `#F3C65D` | Optimism, opportunity, positive highlights |
| Cherry Rose | `#982649` | Passion, alerts, high-emphasis CTAs |
| Deep Purple | `#672564` | Creativity, innovation, premium accents |
| Wisteria | `#CEA8E6` | Adaptability, soft accent, supporting visuals |
| Taupe | `#A47F7B` | Authenticity, warmth, earthy tones |

> **Print note:** Use CMYK values for printed outputs, HEX for web, RGB for digital screens.

### CSS variables (for HTML/CSS/artifact work)

```css
:root {
  /* Primary */
  --nuvho-blue-slate:     #28687f;
  --nuvho-steel-blue:     #6ba1bf;
  --nuvho-teal:           #80b9bf;
  --nuvho-iron-grey:      #414b4c;
  --nuvho-platinum:       #e9eaec;

  /* Secondary / accent */
  --nuvho-tuscan-sun:     #f3c65d;
  --nuvho-cherry-rose:    #982649;
  --nuvho-deep-purple:    #672564;
  --nuvho-wisteria:       #cea8e6;
  --nuvho-taupe:          #a47f7b;

  /* Functional aliases */
  --nuvho-bg:             #f4f7f8;   /* page background */
  --nuvho-card:           #ffffff;   /* card / panel background */
  --nuvho-text:           #414b4c;   /* body text */
  --nuvho-text-muted:     #5a6a6b;   /* secondary / muted text */
}
```

---

## 3. Typography

### Typefaces

| Role | Font | Weights | Usage |
|------|------|---------|-------|
| Display / Brand | **Comfortaa** | 300, 400, 600, 700 | Logo, headings, navigation, buttons, key messaging |
| Body / Editorial | **Raleway** | 300, 400, 500, 600, 700 | Body copy, captions, data, content text |
| Documents / Email fallback | **Arial Narrow** | Regular, Bold | When custom fonts cannot be embedded (Word, email clients) |

**Google Fonts import:**
```html
<link href="https://fonts.googleapis.com/css2?family=Comfortaa:wght@300;400;600;700&family=Raleway:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

### Type scale (web / UI)

| Level | Font | Size | Weight | Colour | Notes |
|-------|------|------|--------|--------|-------|
| H1 | Comfortaa | 30px | 700 | `#28687f` | Page title |
| H2 | Comfortaa | 20px | 600 | `#28687f` | Section heading |
| H3 | Raleway | 15px | 600 | `#414b4c` | Sub-section |
| Body | Raleway | 13px | 300 | `#5a6a6b` | Body copy |
| Label | Comfortaa | 10px | 500 | `#6ba1bf` | UI labels, badges |

---

## 4. Tone of Voice

Nuvho uses three tone pillars that adapt to context while remaining unmistakably Nuvho.

### FUN — Warm, playful, human
**Use for:** Staff stories, team updates, culture content, onboarding welcome messages, social media behind-the-scenes, work anniversaries.

- Conversational, like talking to a friend
- Celebrates people and moments; light humour welcome (never at anyone's expense)
- Short sentences, punchy phrasing; maximum two emojis
- Use first names, say "we" and "our"

> ✓ *"Big news: our Australian team just received another 5-star review. 🎉"*
> ✗ *"Employee X has reached a tenure milestone."*

### INNOVATIVE — Forward-thinking, clear, credible
**Use for:** Platform updates, website product pages, tech explainers, thought leadership, webinars, investor comms.

- Clear and precise — no jargon for its own sake
- Lead with the benefit, then the feature
- Use data and specifics; favour active voice
- Plain English first; define technical terms if needed

> ✓ *"Nuvho's real-time commercial engine lets you make the most effective decisions, day to day."*
> ✗ *"Our system leverages next-generation synergised solutions."*

### BOLD — Confident, direct, results-driven
**Use for:** Sales proposals, pitch decks, outreach emails, service pages, LinkedIn posts to hoteliers, conference keynotes.

- Direct — no qualifiers or throat-clearing
- Open with the outcome, not the process
- Strong verbs: drive, transform, capture, fix
- Zero fluff — every sentence earns its place; single clear CTA

> ✓ *"Your rates are being undercut. We can fix that."*
> ✗ *"Our holistic approach enables synergistic revenue optimisation."*

---

## 5. Spacing Scale

Base unit: **8px**

| Token | Size |
|-------|------|
| XS | 4px |
| SM | 8px |
| MD | 16px |
| LG | 24px |
| XL | 40px |
| 2XL | 64px |

---

## 6. UI Components

### Buttons — Pill style

Buttons use a **pill (fully rounded) shape**. On hover, the button expands by **10px** for interactive feedback.

```html
<!-- Primary solid pill -->
<button style="background:#28687f;color:#fff;border:none;padding:10px 24px;border-radius:50px;font-family:'Comfortaa',sans-serif;font-size:13px;font-weight:600;letter-spacing:0.08em;transition:padding 0.15s ease;">CHECK AVAILABILITY</button>

<!-- Outlined pill -->
<button style="background:transparent;color:#28687f;border:1.5px solid #28687f;padding:10px 24px;border-radius:50px;font-family:'Comfortaa',sans-serif;font-size:13px;font-weight:600;letter-spacing:0.08em;transition:padding 0.15s ease;">LEARN MORE</button>

<!-- Accent CTA (Cherry Rose) -->
<button style="background:#982649;color:#fff;border:none;padding:10px 24px;border-radius:50px;font-family:'Comfortaa',sans-serif;font-size:13px;font-weight:600;letter-spacing:0.08em;">CONTACT US</button>

<!-- Teal variant -->
<button style="background:#80b9bf;color:#fff;border:none;padding:10px 24px;border-radius:50px;font-family:'Comfortaa',sans-serif;font-size:13px;font-weight:600;letter-spacing:0.08em;">VIEW DEMO</button>
```

### Badges

```html
<span style="background:#e9eaec;color:#28687f;padding:4px 12px;border-radius:20px;font-size:11px;font-weight:500;font-family:'Comfortaa',sans-serif;">Revenue Management</span>
<span style="background:#fce8ee;color:#982649;padding:4px 12px;border-radius:20px;font-size:11px;font-weight:500;font-family:'Comfortaa',sans-serif;">Alert</span>
<span style="background:#414b4c;color:#fff;padding:4px 12px;border-radius:20px;font-size:11px;font-weight:500;font-family:'Comfortaa',sans-serif;">Australia</span>
```

### Section / card pattern

```html
<div style="background:#fff;border-radius:12px;padding:2rem;margin-bottom:1rem;border:0.5px solid rgba(0,0,0,0.06);">
  <div style="font-size:10px;font-weight:600;letter-spacing:0.2em;text-transform:uppercase;color:#6ba1bf;margin-bottom:0.5rem;font-family:'Comfortaa',sans-serif;">Section label</div>
  <div style="font-family:'Comfortaa',sans-serif;font-size:20px;font-weight:600;color:#28687f;margin-bottom:1rem;">Section Title</div>
  <div style="font-family:'Raleway',sans-serif;font-size:13px;color:#5a6a6b;line-height:1.75;font-weight:300;">Body content here.</div>
</div>
```

### Iconography

Nuvho uses a **duotone icon style** — two brand colours per icon for depth and personality. Apply using two carefully selected colours from the primary or secondary palette. Icons should remain simple and recognisable; do not add gradients, shadows, or non-brand colours.

---

## 7. Quick-reference card

```
PRIMARY COLOUR   #28687f  Blue Slate
SECONDARY        #6ba1bf  Steel Blue
HIGHLIGHT        #80b9bf  Tropical Teal
TEXT             #414b4c  Iron Grey
SURFACE          #e9eaec  Platinum
BACKGROUND       #f4f7f8  Off White (functional)
CARD BG          #ffffff  White

ACCENT 1         #f3c65d  Tuscan Sun
ACCENT 2         #982649  Cherry Rose
ACCENT 3         #672564  Deep Purple

DISPLAY FONT     Comfortaa (700 headings, 300 tagline)
BODY FONT        Raleway (300 body, 600 labels)
FALLBACK FONT    Arial Narrow (documents & email)
```

---

## 8. Word Document Template (docx)

All Word documents created for Nuvho must follow this layout.

### Cover Page (Page 1)

- **Background:** Full-page solid fill in **Blue Slate `#28687F`**
- **Logo:** White version of the 2026 logo (icon + wordmark) centred or top-aligned
- **Document title:** Large white text, centred, Comfortaa Bold
- **Subtitle / version / date:** Smaller white text below title, Raleway Light
- **No header or footer on cover** — suppress first-page header/footer

```javascript
// Cover page in docx-js
{
  children: [
    new Paragraph({
      alignment: AlignmentType.CENTER,
      spacing: { before: 2880 },
      children: [
        new TextRun({ text: "nuvho", font: "Comfortaa", size: 96, bold: true, color: "FFFFFF" })
      ]
    }),
    new Paragraph({
      alignment: AlignmentType.CENTER,
      children: [
        new TextRun({ text: "SMART HOTELIERS", font: "Comfortaa", size: 24, color: "FFFFFF" })
      ]
    }),
    new Paragraph({ children: [] }),
    new Paragraph({
      alignment: AlignmentType.CENTER,
      spacing: { before: 1440 },
      children: [
        new TextRun({ text: "DOCUMENT TITLE HERE", font: "Comfortaa", size: 56, bold: true, color: "FFFFFF" })
      ]
    }),
    new Paragraph({
      alignment: AlignmentType.CENTER,
      children: [
        new TextRun({ text: "Subtitle or Version · Month Year", font: "Raleway", size: 24, color: "FFFFFF" })
      ]
    }),
    new PageBreak()
  ]
}
// Cover page background: set page shading in XML
// <w:background w:color="28687f"/>
```

### Inner Pages (Page 2+)

- **Header:** None (or optional thin `#28687F` top border)
- **Footer:** Nuvho logo wordmark LEFT, page number + doc name RIGHT
- **Footer divider:** Thin top border in `#28687F`

```javascript
const footer = new Footer({
  children: [
    new Paragraph({
      border: { top: { style: BorderStyle.SINGLE, size: 6, color: "28687f", space: 4 } },
      tabStops: [{ type: TabStopType.RIGHT, position: TabStopPosition.MAX }],
      children: [
        new TextRun({ text: "nuvho", font: "Comfortaa", size: 36, bold: true, color: "28687f" }),
        new TextRun({ text: "\t" }),
        new TextRun({ text: "Document Title  ·  ", font: "Raleway", size: 18, color: "414b4c" }),
        new TextRun({ children: [new PageNumber()], font: "Raleway", size: 18, color: "414b4c" })
      ]
    })
  ]
});
```

### Body / Content Page Styles

| Element | Font | Size | Weight | Colour | Notes |
|---------|------|------|--------|--------|-------|
| H1 | Comfortaa | 22pt | Bold | `#28687f` | Section title |
| H2 | Comfortaa | 16pt | Bold | `#28687f` | Sub-section |
| H3 | Raleway | 12pt | Bold | `#414b4c` | Sub-sub-section |
| Body | Raleway | 11pt | Regular | `#414b4c` | 1.15 line spacing |
| Caption | Raleway | 9pt | Regular | `#6ba1bf` | Figure/table captions |
| Table header | Raleway | 10pt | Bold | `#FFFFFF` | Fill: `#28687f` |
| Table row | Raleway | 10pt | Regular | `#414b4c` | Alternating: white / `#e9eaec` |

### Page Setup

- **Paper:** A4 (11906 × 16838 DXA)
- **Margins:** Top 2.5cm, Bottom 2.5cm, Left 3cm, Right 2.5cm
- **First page:** Different header/footer (suppress cover page header/footer)

**Formal document footer line:**
```
Suite 1/98 Fulcher Road, Red Hill QLD 4059  ·  +61 7 3040 7114  ·  nuvho.com  ·  nuvhohotels.com
```

---

## 9. PowerPoint / Presentation Template (pptx)

**Dimensions:** Widescreen 16:9 — 33.87 cm × 19.05 cm

### Slide 1 — Cover (never modify layout)

| Element | Spec |
|---------|------|
| Left panel (~60%) | Full-bleed hero photography, slightly tilted, wave crop on right edge |
| Right panel (~40%) | Platinum / off-white background; 2026 Full Colour logo centred |
| Top strip | Tropical Teal `#80B9BF`, full width, ~1.2cm height |
| Bottom strip | Tropical Teal `#80B9BF`, full width, ~1.2cm height |

```python
# Cover slide (python-pptx)
# 1. Background: off-white/platinum
# 2. Left ~58%: hero image, ~-1.5° rotation
# 3. Top bar: fill #80b9bf, no border, height Cm(1.2), top=0
# 4. Bottom bar: fill #80b9bf, no border, height Cm(1.2), anchored to bottom
# 5. Right panel: 2026 Full Colour logo PNG centred
#    Use: PNG/Nuvho Logo 2026_Full Colour.png
```

### Slide 2–N — Content Slides

| Element | Spec |
|---------|------|
| Header bar | Full-width, ~2.2cm, Steel Blue `#6A9FB5`; small white logo top-left |
| Wave sweep | Two diagonal shapes below header — layered `#6a9fb5` / `#8fbccc` |
| Body area | White/off-white, from ~Cm(3.7) to ~Cm(17.5) |
| Footer bar | Full-width, ~1.2cm, Iron Grey `#414B4C`; white icon logo bottom-right |

```python
# Header bar
header.fill.fore_color.rgb = RGBColor(0x6a, 0x9f, 0xb5)
# Wave: two overlapping parallelograms below header (back: #8fbccc, front: #6a9fb5)
# Logo in header: PNG/Nuvho Logo 2026_White.png, left=0.3cm, top=0.3cm, height=1.5cm
# Footer bar: RGBColor(0x41, 0x4b, 0x4c)
# Icon in footer: PNG/Nuvho Logo 2026_Icon - White.png, right-aligned, height=0.9cm
```

### Presentation colour usage

| Element | Colour | HEX |
|---------|--------|-----|
| Header bar | Steel Blue | `#6a9fb5` |
| Wave back layer | Light Steel | `#8fbccc` |
| Footer bar | Iron Grey | `#414b4c` |
| Slide title | Blue Slate | `#28687f` |
| Body text | Iron Grey | `#414b4c` |
| Accent / highlight | Cherry Rose | `#982649` |
| Dividers / rules | Tropical Teal | `#80b9bf` |

### Presentation typography

| Element | Font | Size | Weight |
|---------|------|------|--------|
| Slide title | Comfortaa | 28–32pt | Bold |
| Section heading | Comfortaa | 20pt | SemiBold |
| Body / bullets | Raleway | 14–16pt | Regular |
| Caption / footnote | Raleway | 10pt | Light |

---

## Version Log

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2025 | Initial release — colours, typography, logo, spacing, UI components |
| 1.1.0 | 2025 | Added Word document template (cover page + footer) |
| 1.2.0 | 2026-04-23 | Added PowerPoint / Presentation template (Section 8) |
| 2.0.0 | 2026-06-10 | **Major update — 2026 Brand Style Guide.** New 2026 logo (circular icon + wordmark), local PNG paths added. Colour names updated (Blue Slate, Steel Blue, Tropical Teal, Iron Grey, Platinum). Secondary colour palette added (Tuscan Sun, Cherry Rose, Deep Purple, Wisteria, Taupe). Body font changed from Open Sans → Raleway. Arial Narrow added as document/email fallback. Tone of voice section added (Fun, Innovative, Bold). Buttons updated to pill shape with hover expansion. Iconography section (duotone style) added. CSS variables updated. |
