# Quick Reference Guide

Fast lookup tables for design decisions.

---

## Product Type → Complete Aesthetic

| Product Type | Aesthetic | Primary Color | Typography | Spacing | Key Feature |
|--------------|-----------|---------------|------------|---------|-------------|
| **B2B SaaS** | Modern minimalism | Indigo #6366F1 | Inter (all) | 8px grid, generous | Clean professional |
| **Developer Tool** | Brutalist dark | Black #0A0A0A | Inter + JetBrains Mono | 4px grid, tight | Keyboard-first |
| **Meditation** | Wabi-sabi | Sand #E7D7C1 | Crimson Pro + Satoshi | 64-96px gaps | Breathing animations |
| **Wellness** | Warm minimalism | Teal #14B8A6 | Crimson Pro + Satoshi | 48-64px gaps | Soft, natural |
| **Language Learning** | Neo-Memphis | Purple #7C3AED | Space Grotesk + Inter | Varied, playful | Bouncy, energetic |
| **Fitness/Social** | Neo-Memphis | Orange #F97316 | Space Grotesk + Inter | 32-48px gaps | High energy |
| **Fintech** | Clean confidence | Indigo #6366F1 | Inter + JetBrains Mono | 8px grid, generous | Number-focused |
| **Banking** | Swiss minimal | Indigo #6366F1 | Inter (all) | 8px grid, structured | Trust, clarity |
| **E-commerce (Fashion)** | Modern minimal | Black #000000 | Inter (all) | 8px grid, normal | Product focus |
| **E-commerce (Lifestyle)** | Organic | Green #059669 | Inter or serif | 8px grid, airy | Natural feel |
| **Pet Care** | Friendly professional | Teal #00A896 | Inter (all) | 48-64px gaps | Warm trustworthy |
| **Blog/Editorial** | Typography-focused | Black #000000 | Playfair + Inter | Narrow columns | Readability first |
| **Newsletter** | Modern editorial | Black #000000 | Crimson Pro + Inter | 680px max width | Clean, scannable |
| **Creative Portfolio** | Bold editorial | Black #000000 | Mixed serif + sans | Asymmetric | Experimental |
| **Games** | Vaporwave/Y2K | Neon pink #FF00FF | Rounded, playful | Varied, chaotic | High energy |

---

## Emotion → Color Psychology

| Desired Emotion | Primary Color | Secondary Color | Temperature | Use For |
|----------------|---------------|-----------------|-------------|---------|
| **Trust** | Indigo #6366F1 | White #FFFFFF | Cool | Finance, B2B, healthcare |
| **Calm** | Teal #14B8A6 | Sand #E7D7C1 | Cool → Warm | Wellness, meditation |
| **Grounded** | Sand #E7D7C1 | Brown #78350F | Warm | Natural products, organic |
| **Energy** | Orange #F97316 | Yellow #FBBF24 | Warm | Social, fitness, creative |
| **Joy** | Yellow #FCD34D | Orange #FB923C | Warm | Consumer apps, playful |
| **Playful** | Purple #7C3AED | Pink #EC4899 | Warm | Creative, youth brands |
| **Creative** | Purple #7C3AED | Yellow #FCD34D | Mixed | Design tools, creative apps |
| **Professional** | Near-black #111827 | Gray #6B7280 | Neutral-cool | Corporate, serious |
| **Trustworthy** | Indigo #6366F1 | Emerald #10B981 | Cool | Finance, health, services |
| **Natural** | Green #059669 | Brown #78350F | Warm-earth | Organic, outdoor, eco |
| **Premium** | Black #000000 | Gold #F59E0B | Neutral + accent | Luxury, high-end |
| **Modern** | Purple #8B5CF6 | White #FFFFFF | Cool-neutral | Tech, startups, innovation |
| **Friendly** | Teal #00A896 | Peach #FFB085 | Warm | Consumer services, community |
| **Sophisticated** | Near-black #111827 | Burgundy #991B1B | Neutral-warm | Editorial, mature brands |

**Color Rules:**
- Limit to 4-5 colors: 1 primary + 2 neutrals + 1-2 accents
- Avoid pure black #000000 for text → use #111827
- Avoid #3B82F6 (overused SaaS blue)
- Stay within temperature (all warm OR all cool) + neutral

---

## Typography Pairing Quick Guide

| Vibe | Heading Font | Body Font | Code/Data | When |
|------|--------------|-----------|-----------|------|
| **Warm sophisticated** | Crimson Pro (serif) | Satoshi (sans) | - | Wellness, lifestyle |
| **Modern friendly** | Space Grotesk (sans) | Inter (sans) | - | Consumer apps |
| **Professional clean** | Inter (sans) | Inter (sans) | JetBrains Mono | SaaS, corporate |
| **Editorial classic** | Playfair Display (serif) | Source Sans (sans) | - | Blogs, magazines |
| **Bold editorial** | Fraunces (display) | Inter (sans) | - | Modern publications |
| **Technical** | Inter (sans) | Inter (sans) | JetBrains Mono | Developer tools |
| **Minimal premium** | Inter Display (sans) | Inter (sans) | - | Luxury, high-end |
| **Playful creative** | Space Grotesk (geometric) | Inter (sans) | - | Creative, playful |
| **Traditional trustworthy** | Crimson Pro (serif) | Crimson Pro (serif) | - | Legal, traditional |
| **Modern serif** | Fraunces (serif) | Inter (sans) | - | Contemporary editorial |

**Font Pairing Rules:**
- Max 2-3 fonts (heading, body, code/accent)
- Serif + sans = classic contrast (most versatile)
- Same family = cohesive consistency (safest)
- Monospace ONLY for code/data/numbers
- Body line-height: 1.5-1.8 | Heading line-height: 1.1-1.3

**Avoid:**
- Inter everywhere (too generic for SaaS)
- Roboto (overused in consumer apps)
- Arial, Helvetica (generic system fonts)
- More than 3 font families
- Decorative fonts for body text

---

## Spacing System Reference

### By Product Type

| Product Type | Base Unit | Section Gaps | Component Padding | Feel |
|--------------|-----------|--------------|-------------------|------|
| Developer tools | 4px | 16-32px | 8-12px | Tight, dense |
| SaaS products | 8px | 64-96px | 16-24px | Generous, clean |
| Consumer apps | 8px | 32-64px | 16-24px | Balanced |
| Wellness/meditation | 8-16px | 64-128px | 24-32px | Very airy |
| E-commerce | 8px | 48-64px | 16-24px | Normal, scannable |
| Editorial/blogs | 8px | 48-64px | 24-32px | Reading-focused |

### Standard 8px Grid Scale

| Size | Use For | Example |
|------|---------|---------|
| 4px | Icon + text gap, tight spacing | Developer tools |
| 8px | Small gaps, related items | List items, form fields |
| 16px | Component padding | Button padding, card padding |
| 24px | Small section gaps | Between features |
| 32px | Medium section gaps | Between major sections |
| 48px | Large section gaps | Hero → features |
| 64px | XL gaps | Major page sections |
| 96px | 2XL gaps | Very generous layouts |
| 128px | 3XL gaps | Extreme whitespace (wellness) |

**Rules:**
- Stick to multiples of base unit (4px or 8px)
- Section spacing > component spacing (hierarchy)
- Tighter spacing = more professional/technical
- Generous spacing = more premium/calming

---

## Motion & Animation Timing

| Timing | Use For | Easing | Product Type |
|--------|---------|--------|--------------|
| **100-150ms** | Instant feedback, hover states | Linear or ease-out | Developer tools, power users |
| **200ms** | Button clicks, tooltips | Ease-in-out | SaaS, standard interactions |
| **250-300ms** | Page transitions, modals | Ease-in-out | Consumer apps, standard |
| **300-400ms** | Smooth transitions | Ease-in-out | Wellness, premium feel |
| **400-600ms** | Calming effects | Ease-in-out | Meditation, luxury |
| **600ms+** | Breathing animations, ambient | Custom ease | Meditation features only |

**Easing Functions:**
- **ease-in-out:** Default for 90% of transitions
- **spring/bounce:** Playful consumer apps only
- **linear:** Continuous animations (spinners, progress bars)
- **ease-out:** Elements entering screen
- **ease-in:** Elements leaving screen

**Motion Style by Product:**
- **Developer tools:** Instant (100ms), functional only
- **SaaS:** Fast (200ms), micro-interactions
- **Consumer apps:** Standard (250-300ms), bouncy allowed
- **Wellness:** Slow (300-600ms), calming
- **E-commerce:** Fast-standard (200ms), product focus

---

## Border Radius Reference

| Product Type | Small (buttons) | Medium (cards) | Large (modals) |
|--------------|-----------------|----------------|----------------|
| Brutalist/developer | 0-2px | 0-4px | 0-4px |
| Modern SaaS | 6-8px | 8-12px | 12-16px |
| Consumer friendly | 8-12px | 12-16px | 16-24px |
| Playful | 12-16px | 16-24px | 24-32px |
| Pills/very rounded | 24-40px | 16-24px | 16px |

**Rules:**
- Pick 2-3 values and use consistently
- Sharp corners (0-4px) = technical, brutalist
- Medium (6-12px) = modern, professional
- Rounded (12-24px) = friendly, approachable
- Pills (40px) = playful, but use sparingly

---

## Shadow Reference

| Shadow Type | CSS Value | Use For |
|-------------|-----------|---------|
| **None** | none | Brutalist, flat design, developer tools |
| **Subtle** | 0 1px 3px rgba(0,0,0,0.05) | Minimal products, light touch |
| **Standard** | 0 2px 8px rgba(0,0,0,0.08) | Most SaaS products, cards |
| **Medium** | 0 4px 16px rgba(0,0,0,0.1) | Elevated cards, modals |
| **Strong** | 0 8px 24px rgba(0,0,0,0.15) | Dropdowns, popovers |
| **Colorful** | 0 8px 24px rgba(99,102,241,0.2) | Playful brands (use brand color) |

**Rules:**
- Developer tools: NO shadows (flat)
- SaaS/corporate: Subtle to standard
- Consumer apps: Standard to medium
- Playful: Can use colorful shadows

---

## Common Anti-Patterns to Always Avoid

### Typography
- ❌ Inter (if B2B SaaS - 70% use it)
- ❌ Roboto (if consumer app - overused)
- ❌ Arial, Helvetica (generic)
- ❌ More than 3 fonts total
- ❌ Decorative fonts for body text

### Colors
- ❌ #3B82F6 (extremely overused SaaS blue)
- ❌ Pure black #000000 for text
- ❌ More than 5 colors
- ❌ Rainbow gradients (2018 trend)
- ❌ Generic purple → pink gradient

### Spacing
- ❌ Arbitrary values (13px, 19px, 27px)
- ❌ Not using a grid system
- ❌ Inconsistent gaps

### Layout
- ❌ Centered everything (lazy)
- ❌ Generic card grid everywhere
- ❌ Stock photography

### Category Clichés
- ❌ Meditation: Lotus, purple/pink, chakras
- ❌ Fintech: Navy + green, serious corporate
- ❌ Developer: Matrix green on black
- ❌ SaaS: "Empower your team" copy
- ❌ Wellness: Stock photos of yoga poses

---

## Decision Tree

**Use this for quick decisions:**

```
What's the product category?
├─ B2B SaaS → Template 1 (Modern SaaS)
├─ Developer tool → Template 2 (Dark mode)
├─ Wellness/meditation → Template 3 (Wabi-sabi)
├─ Consumer app → Template 4 (Neo-Memphis)
└─ Other → Check product type table above

What emotion should it evoke?
├─ Trust → Indigo #6366F1
├─ Calm → Teal #14B8A6 or Sand #E7D7C1
├─ Energy → Orange #F97316 or Yellow #FCD34D
├─ Playful → Purple #7C3AED or Pink #EC4899
└─ Professional → Near-black #111827

What typography vibe?
├─ Warm → Serif heading + sans body
├─ Modern → Geometric sans (Space Grotesk)
├─ Professional → Inter or similar (same family)
├─ Editorial → Serif heading + serif body
└─ Technical → Sans + monospace for code

How should motion feel?
├─ Instant (developer) → 100-150ms
├─ Standard (most products) → 200-300ms
├─ Calming (wellness) → 300-600ms
└─ Breathing (meditation) → 6s cycles
```

---

## Success Checklist

Use before finalizing any aesthetic prompt:

☑ Colors: HEX codes provided (not "use blue")
☑ Typography: Font names + weights specified
☑ Spacing: Specific values from grid
☑ Motion: Timing in milliseconds
☑ AVOID list: Explicit anti-patterns included
☑ Total colors: 4-5 maximum
☑ Total fonts: 2-3 maximum
☑ Emotion matches color/aesthetic choice
☑ Template appropriate for product type

---

**Use this guide when:** You need a fast decision on colors, fonts, spacing, or motion without deep analysis.
