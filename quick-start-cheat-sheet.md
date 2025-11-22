# Design Theme System - Quick Start Cheat Sheet

One-page reference for generating professional design themes fast.

---

## The 5-Minute Workflow

```
1. Gather 3-5 moodboard examples
   ↓
2. Share with Claude: "Analyze this moodboard for [product]"
   ↓
3. Get extracted design tokens
   ↓
4. Use aesthetic prompt for all design work
   ↓
5. Maintain consistency across project
```

---

## Moodboard Quick Tips

✅ **DO:**
- Pick 3-7 examples (not more)
- Choose cohesive style (share visual DNA)
- Mix real products + aspirational concepts
- Include competitors + aspirations
- Provide product context

❌ **DON'T:**
- Mix conflicting aesthetics (brutalism + wabi-sabi)
- Collect 15+ random examples
- Use only Dribbble concepts (add real products)
- Skip context (tell Claude what you're building)

---

## Product Type → Aesthetic Movement

| Your Product | Try This Aesthetic |
|--------------|-------------------|
| B2B SaaS | Modern SaaS Minimalism (Linear style) |
| Developer Tool | Brutalism Dark Mode |
| Consumer App | Neo-Memphis or Glassmorphism |
| Meditation/Wellness | Wabi-sabi Warm Minimalism |
| Fintech | Clean Confidence (Stripe style) |
| Language Learning | Playful Neo-Memphis |
| E-commerce | Modern Minimalism or Organic |
| Editorial/Blog | Swiss Typography or Editorial Serif |

---

## Emotion → Color Guide

| Desired Emotion | Colors to Use |
|----------------|---------------|
| Trust | Indigo #6366F1, Blue #2563EB |
| Calm | Teal #14B8A6, Sand #E7D7C1 |
| Energy | Orange #F97316, Yellow #FBBF24 |
| Playful | Purple #7C3AED, Pink #EC4899 |
| Professional | Near-black #111827, Gray #6B7280 |
| Natural/Organic | Green #059669, Brown #78350F |
| Premium | Black #000000, Gold #F59E0B |

**Color Rules:**
- Limit to 4-5 colors: 1 primary + 2 neutrals + 1-2 accents
- Avoid pure black (#000) for text → use #111827
- Avoid #3B82F6 (overused SaaS blue)

---

## Typography Pairing Shortcuts

**Professional (SaaS, corporate):**
```
Inter (headings + body) - one font, varied weights
```

**Warm Sophisticated (wellness, lifestyle):**
```
Crimson Pro (serif headings) + Satoshi (sans body)
```

**Modern Friendly (consumer apps):**
```
Space Grotesk (sans headings) + Inter (sans body)
```

**Editorial (blogs, content):**
```
Playfair Display (serif headings) + Inter (sans body)
```

**Technical (developer tools):**
```
Inter (UI) + JetBrains Mono (code/data)
```

**Rules:**
- Max 2-3 fonts (heading, body, code/accent)
- Body line-height: 1.5-1.8
- Heading line-height: 1.1-1.3

---

## Spacing System (8px Grid)

| Size | Use For |
|------|---------|
| 4px | Icon + text gap |
| 8px | Related items |
| 16px | Component padding |
| 24px | Small section gaps |
| 32px | Medium section gaps |
| 48px | Large section gaps |
| 64px | Major section separation |
| 96px | Very generous spacing |

**Product-specific:**
- **Developer tools:** Tight (4px base)
- **Most products:** Normal (8px base)
- **Wellness/luxury:** Generous (16px+ jumps)

---

## Motion Timing Guide

| Timing | Use For |
|--------|---------|
| 100-150ms | Hover states, developer tools, instant feedback |
| 200-300ms | Page transitions, most consumer products |
| 300-600ms | Wellness apps, calming effects, luxury |
| 600ms+ | Breathing animations, ambient effects |

**Easing:**
- **ease-in-out:** Default for most transitions
- **spring/bounce:** Playful consumer apps
- **linear:** Continuous animations (spinners)

---

## Common Mistakes to Avoid

❌ **Too many colors** → Use 4-5 max
❌ **Random spacing** (12px, 19px, 27px) → Use 8px grid
❌ **More than 3 fonts** → Heading + body + code max
❌ **No "AVOID" list** → AI defaults to generic
❌ **Vague descriptions** → "Make it modern" vs "Brutalist dark mode with purple accent"

---

## Aesthetic Prompt Template

Copy and fill in:

```markdown
[PRODUCT NAME] AESTHETIC PROMPT

Style: [Aesthetic movement] - [3 keywords]

Typography:
- [Heading font] ([weights]) for headings
- [Body font] ([weights]) for body

Colors:
- Primary: [HEX] ([purpose])
- Secondary: [HEX] ([purpose])
- Accent: [HEX] ([purpose])
- Text: [HEX]
- Background: [HEX]

Motion:
- [Timing] ([ms])
- [Easing type]
- Purpose: [functional/delight]

Background:
- [Description]

Layout:
- [Spacing approach]
- [Border radius]
- [Shadow style]

AVOID:
- Typography: [fonts to skip]
- Colors: [overused colors]
- Patterns: [generic layouts]
- Elements: [clichés]
```

---

## Quick Decision Tree

```
Have visual examples you like?
├─ YES → Use moodboard workflow
│   └─ Share 3-5 URLs with Claude
│
└─ NO → Use framework
    ├─ Know your emotion? → Jump to emotion→color mapping
    ├─ Know your aesthetic? → Use reference library
    └─ Tight deadline? → Use pre-built template
```

---

## Copy-Paste Prompts

### Moodboard Analysis
```
Analyze this moodboard for [product type]:

1. [URL or description]
2. [URL or description]
3. [URL or description]

Extract colors, typography, spacing patterns, and create
a complete aesthetic prompt.
```

### Quick Theme Request
```
Create a design theme for [product name] - a [product type]
targeting [audience]. The vibe should be [3 emotions].

Use [aesthetic movement] style.

AVOID: [list specific anti-patterns]
```

### Design Implementation
```
Create [component/page] for [product] using this aesthetic:

[Paste your aesthetic prompt]
```

---

## Emergency Fixes

**Design feels generic?**
→ Add specific "AVOID" list (Inter, #3B82F6, card grids)

**Colors don't match?**
→ Limit to 3-4 colors, check temperature (all warm or all cool)

**Spacing feels off?**
→ Apply 8px grid strictly (no arbitrary values)

**Typography unclear?**
→ Increase heading/body contrast (3:1 size ratio minimum)

**Too busy?**
→ Remove decoration, increase whitespace, limit colors

---

## Where to Find Inspiration

**Design Portfolios:**
- Dribbble.com (concepts)
- Behance.net (case studies)
- Awwwards.com (award-winning sites)

**Real Products:**
- SaaS: linear.app, notion.so, stripe.com
- Consumer: spotify.com, headspace.com
- Developer: vercel.com, github.com

**Curated Collections:**
- Godly.website (modern sites)
- Lapa.ninja (landing pages)
- SiteInspire.com (categorized)

---

## Success Checklist

Before finalizing any theme:

☑ Colors limited to 4-5 max
☑ All spacing from 8px grid
☑ 2-3 fonts maximum
☑ "AVOID" list included in prompt
☑ Emotion matches color/aesthetic choice
☑ Typography hierarchy clear (3:1 size ratio)
☑ Consistent border radius (pick 2-3 values)
☑ Motion timing appropriate for product type
☑ Real examples referenced (not just descriptions)
☑ Prompt saved for project consistency

---

## File Structure Reference

```
design-theme-system/
├── README.md ← Start here
├── framework.md ← Systematic approach
├── moodboard-guide.md ← How to analyze
├── prompt-templates.md ← Pre-built templates
├── theme-examples.md ← 5 complete examples
├── reference-library.md ← Design movements, color psychology
├── quick-start-cheat-sheet.md ← This file
└── tools/
    └── moodboard-analyzer.html ← Interactive tool
```

---

## Next Steps

1. **First time?** → Read [README.md](README.md) (5 min overview)
2. **Have examples?** → Read [moodboard-guide.md](moodboard-guide.md)
3. **Starting from scratch?** → Read [framework.md](framework.md)
4. **Need inspiration?** → Browse [reference-library.md](reference-library.md)
5. **Ready to build?** → Copy template from [prompt-templates.md](prompt-templates.md)

---

**Pro tip:** Print this cheat sheet. Keep it visible when working on design projects. Reference before every major UI decision.

**Version:** 1.0 | **Last updated:** 2025-10-23
