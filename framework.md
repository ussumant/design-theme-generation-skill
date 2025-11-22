# Design Theme Framework

A systematic 4-step approach for generating professional design themes from product context.

---

## Overview

This framework helps you move from **vague design intuition** to **concrete aesthetic decisions** through a structured process.

### When to Use This Framework

- Starting a new design project without clear visual direction
- Need to articulate "the vibe" to designers or AI
- Want systematic approach instead of random aesthetic choices
- Building a design system from scratch

### When to Skip to Moodboard

- Already have visual examples you love → Go directly to [moodboard-guide.md](moodboard-guide.md)
- Redesigning to match competitor → Analyze their site as moodboard
- Have clear aesthetic reference ("make it like Linear") → Find examples, analyze

---

## The 4-Step Framework

```
1. PRODUCT CONTEXT
   ↓
2. AESTHETIC ANCHOR
   ↓
3. DESIGN TOKENS
   ↓
4. ANTI-PATTERNS
```

---

## Step 1: Product Context Analysis

### Questions to Answer

#### 1.1 What is the product?
Be specific about category and unique angle:

❌ **Too vague:** "A social app"
✅ **Specific:** "A social fitness app for runners to share routes and compete on segments"

❌ **Too vague:** "Meditation app"
✅ **Specific:** "Minimalist meditation timer focused on breath work, targeting beginners who find Headspace too busy"

#### 1.2 What emotion should users feel?
Pick 2-3 emotional responses:

**Common emotions and their design implications:**

| Emotion | Design Direction |
|---------|------------------|
| **Trust** | Clean lines, professional typography, subtle colors |
| **Joy** | Bright colors, playful typography, bouncy animations |
| **Calm** | Soft colors, ample whitespace, slow motion |
| **Energy** | Bold colors, dynamic layouts, fast motion |
| **Focus** | Minimal UI, monospace fonts, dark mode |
| **Warmth** | Earth tones, rounded shapes, friendly fonts |
| **Sophistication** | Serif fonts, restrained palette, elegant spacing |
| **Playfulness** | Asymmetric layouts, varied fonts, unexpected colors |

**Example:**
- Meditation app → Calm, Grounded, Present
- Fintech app → Trust, Confidence, Clarity
- Language learning → Joy, Progress, Energy
- Developer tool → Focus, Power, Efficiency

#### 1.3 Who is the audience?
Define by psychographics, not just demographics:

❌ **Demographic only:** "25-35 year old professionals"
✅ **Psychographic:** "Design-conscious professionals who value craft and hate clutter. Read newsletters like Dense Discovery. Use tools like Linear and Notion."

**Why this matters:**
- Audience determines acceptable aesthetic risk
- Informs sophistication level of design choices
- Guides technical vs emotional language balance

#### 1.4 What's the anti-pattern to avoid?
Every product category has design clichés to dodge:

**Common anti-patterns by category:**

| Product Type | Common Anti-Pattern | Why to Avoid |
|--------------|---------------------|--------------|
| SaaS | Corporate blue (#3B82F6), gradient buttons | Every SaaS looks the same |
| Meditation | Purple/pink gradients, lotus imagery | Cliché, not authentic |
| Fintech | Navy + green, serious corporate tone | Intimidating, cold |
| Learning | Duolingo owl, streaks everywhere | Anxiety-inducing |
| Health | Medical white/blue, clinical feel | Cold, impersonal |
| Creative tools | Rainbow gradients, chaotic layouts | Overwhelming |

**Example anti-pattern statements:**
- "Avoid Duolingo's gamification overload and streak anxiety"
- "Avoid corporate SaaS blue and generic card layouts"
- "Avoid clinical medical white and sterile aesthetics"

---

## Step 2: Aesthetic Anchor Selection

### What is an Aesthetic Anchor?

A **design movement, cultural style, or visual reference** that matches your desired emotion.

Think of it as a North Star for all design decisions.

### Emotion → Aesthetic Movement Mapping

#### For CALM products (meditation, journaling, wellness):

| Aesthetic | Vibe | Key Characteristics |
|-----------|------|---------------------|
| **Wabi-sabi** | Japanese imperfection | Organic shapes, earth tones, asymmetry, texture |
| **Warm Minimalism** | Scandinavian hygge | Clean but cozy, natural materials, soft edges |
| **Swiss Poster** | Ordered tranquility | Grid-based, serif typography, restrained color |

#### For ENERGETIC products (fitness, games, social):

| Aesthetic | Vibe | Key Characteristics |
|-----------|------|---------------------|
| **Neo-Memphis** | 80s revival playful | Geometric shapes, bold colors, asymmetric |
| **Vaporwave** | Retro futuristic | Gradients, chrome effects, cyber aesthetics |
| **Y2K/Frutiger Aero** | Early 2000s optimism | Glassy UI, bright colors, glossy |

#### For PROFESSIONAL products (SaaS, finance, enterprise):

| Aesthetic | Vibe | Key Characteristics |
|-----------|------|---------------------|
| **Brutalism** | Raw functionality | Monospace fonts, high contrast, no decoration |
| **Swiss International** | Corporate clarity | Grid system, Helvetica, neutral colors |
| **Modern SaaS Minimalism** | Linear/Stripe style | Clean, purple accents, subtle shadows |

#### For CREATIVE products (design tools, portfolios):

| Aesthetic | Vibe | Key Characteristics |
|-----------|------|---------------------|
| **Bauhaus** | Form follows function | Primary colors, geometric shapes, sans-serif |
| **Maximalist Editorial** | Magazine energy | Mixed typography, bold layouts, image-heavy |
| **Glassmorphism** | Frosted future | Translucent layers, blur effects, light |

#### For TRUSTWORTHY products (finance, health, legal):

| Aesthetic | Vibe | Key Characteristics |
|-----------|------|---------------------|
| **Editorial Serif** | New York Times | Serif typography, structured grids, tradition |
| **Clean Confidence** | Stripe/Wise | Minimal, subtle color, ample whitespace |
| **Modern Medical** | Warm professionalism | Soft blues, friendly sans-serif, accessible |

### How to Choose

Ask: **"If this product were a physical space, what would it feel like?"**

Examples:
- Meditation app → Japanese tea room (Wabi-sabi)
- Fintech app → Modern art museum (Clean Confidence)
- Developer tool → Industrial loft (Brutalism)
- Language learning → Music festival (Neo-Memphis)

### Reference Examples

For each chosen aesthetic, find 2-3 real-world examples:
- Websites that nail the vibe
- Apps with similar feel
- Dribbble/Behance concepts
- → These become your **moodboard** (Step 3 input)

---

## Step 3: Design Tokens Translation

### What are Design Tokens?

Concrete values extracted from your aesthetic anchor:
- Colors (hex codes)
- Typography (font names + weights)
- Spacing (px/rem scale)
- Border radius (px values)
- Shadows (blur + opacity)
- Motion (timing + easing)

### Token Extraction Template

```markdown
AESTHETIC: [Your chosen movement]

COLORS:
Primary: [HEX] - [purpose/mood]
Secondary: [HEX] - [purpose/mood]
Accent: [HEX] - [purpose/mood]
Text: [HEX] - [purpose/mood]
Background: [HEX] - [purpose/mood]

TYPOGRAPHY:
Headings: [Font Name] - [weights]
Body: [Font Name] - [weights]
Accent/Code: [Font Name] - [weights] (optional)

SPACING SCALE:
xs: 4px
sm: 8px
md: 16px
lg: 24px
xl: 32px
2xl: 48px
[adjust based on aesthetic - tight vs airy]

BORDER RADIUS:
Buttons/inputs: [px]
Cards: [px]
Modals: [px]

SHADOWS:
Subtle: [CSS shadow value]
Medium: [CSS shadow value]
Strong: [CSS shadow value]

MOTION:
Timing: [ms] (fast 150ms, normal 200ms, slow 300ms)
Easing: [ease-in-out / spring / linear]
Style: [micro-interactions only / full animations / none]
```

### Aesthetic → Token Examples

#### Wabi-sabi (Meditation App)

```markdown
COLORS:
Primary: #E7D7C1 (warm sand - grounding)
Secondary: #2D3047 (deep indigo - contemplation)
Accent: #F26B5E (soft coral - gentle energy)
Text: #2D3047 (indigo - readable warmth)
Background: #F5EFE6 (off-white sand)

TYPOGRAPHY:
Headings: Crimson Pro (300, 400, 600) - classical, timeless
Body: Satoshi (400, 500) - modern but warm
Accent: [none]

SPACING: Generous (airy)
RADIUS: Soft (8-16px)
SHADOWS: Minimal, organic blur
MOTION: Slow (300ms+), breathing animations
```

#### Brutalism (Developer Tool)

```markdown
COLORS:
Primary: #000000 (pure black - stark)
Secondary: #FFFFFF (pure white - contrast)
Accent: #00FF00 (terminal green - code)
Text: #000000 on white, #FFFFFF on black
Background: #FFFFFF (high contrast)

TYPOGRAPHY:
Headings: IBM Plex Mono (700) - technical
Body: IBM Plex Mono (400, 500) - monospace only
Accent: [same font, all mono]

SPACING: Tight to normal (functional)
RADIUS: 0px (sharp corners)
SHADOWS: None (flat)
MOTION: Instant (0ms) or very fast (100ms)
```

#### Neo-Memphis (Language Learning)

```markdown
COLORS:
Primary: #7C3AED (electric violet - creative)
Secondary: #FCD34D (sunshine yellow - joy)
Accent: #F26B5E (coral - playful)
Text: #1E293B (deep navy - readable)
Background: #FEF3C7 (warm cream - friendly)

TYPOGRAPHY:
Headings: Space Grotesk (500, 700) - geometric, modern
Body: Inter (400, 500) - clean, readable
Accent: [none]

SPACING: Varied (asymmetric but balanced)
RADIUS: Mixed (4px + 16px variety)
SHADOWS: Colorful, offset (not centered)
MOTION: Bouncy (spring physics), playful
```

### Common Token Mistakes

❌ **Too many colors:** 7+ colors = visual chaos
✅ **Limit to 4-5:** 1 primary, 1-2 neutrals, 1-2 accents

❌ **Random spacing:** 12px, 19px, 27px (arbitrary)
✅ **Scale-based:** 8px, 16px, 24px, 32px (4 or 8px base)

❌ **Font soup:** 4+ different fonts
✅ **2-3 max:** 1 for headings, 1 for body, optional accent

❌ **Inconsistent radius:** 3px, 7px, 12px, 18px
✅ **2-3 values:** 4px (small), 8px (medium), 16px (large)

---

## Step 4: Anti-Pattern Definition

### Why Define What to Avoid?

AI and designers default to safe, generic choices. Explicitly stating "AVOID" prevents clichés.

### Anti-Pattern Template

```markdown
AVOID THE FOLLOWING:

TYPOGRAPHY:
- [Generic fonts like Inter, Roboto, Arial]
- [Inappropriate styles like Comic Sans for serious apps]

COLORS:
- [Overused colors like #3B82F6 SaaS blue]
- [Off-brand palettes like cold grays for warm products]

LAYOUTS:
- [Generic card grids]
- [Hero section clichés]
- [Overused patterns]

VISUAL ELEMENTS:
- [Stock photography]
- [Generic icons]
- [Cliché imagery like lotus flowers for meditation]

MOTION:
- [Excessive animations]
- [Slow load times from heavy effects]

CONTENT TONE:
- [Corporate speak]
- [Overly casual if inappropriate]
```

### Category-Specific Avoid Lists

#### SaaS Products
```markdown
AVOID:
- Typography: Inter, Roboto (everyone uses these)
- Colors: Generic blue (#3B82F6), teal gradients
- Layouts: Left nav + right content (default SaaS layout)
- Elements: Generic geometric backgrounds
- Tone: "Empower your team to achieve more" (buzzwords)
```

#### Consumer Apps
```markdown
AVOID:
- Typography: Default system fonts
- Colors: Rainbow gradients (2018 trend)
- Layouts: Bottom tab bar only (iOS default)
- Elements: Gamification overload (coins, streaks, badges)
- Tone: "You got this!" (toxic positivity)
```

#### Content/Editorial
```markdown
AVOID:
- Typography: Single font weight (need hierarchy)
- Colors: Pure black text on pure white (harsh)
- Layouts: Full-width paragraphs (hard to read)
- Elements: Centered everything (amateurish)
- Tone: Clickbait headlines
```

---

## Putting It All Together

### Complete Framework Example: Fintech Consumer App

#### Step 1: Product Context
```markdown
PRODUCT: Personal finance app for millennials/Gen Z who feel overwhelmed by traditional banking

EMOTION: Confidence, Clarity, Empowerment (not anxiety)

AUDIENCE: 25-40 year olds who use Notion, read newsletters, value design. Intimidated by traditional finance apps.

ANTI-PATTERN: Corporate bank navy/green, serious tone, complicated jargon
```

#### Step 2: Aesthetic Anchor
```markdown
AESTHETIC: "Clean Confidence" (inspired by Stripe, Wise, Monzo)

REFERENCES:
- Stripe.com homepage (minimal, elegant)
- Wise.com (friendly but trustworthy)
- Mercury.com (modern banking done right)

WHY IT WORKS: Professional enough to trust with money, modern enough to feel accessible
```

#### Step 3: Design Tokens
```markdown
COLORS:
Primary: #6366F1 (indigo - trustworthy but not corporate)
Secondary: #10B981 (emerald - financial growth)
Accent: #F59E0B (amber - highlights)
Text: #111827 (near-black - professional)
Background: #FFFFFF (clean white)

TYPOGRAPHY:
Headings: Inter Display (600, 700) - modern, professional
Body: Inter (400, 500) - consistent, readable
Numbers: JetBrains Mono (500) - financial data clarity

SPACING: 8px base grid, generous whitespace
RADIUS: 8px (modern but not playful)
SHADOWS: Subtle (0 2px 8px rgba(0,0,0,0.1))
MOTION: Fast (200ms), functional not decorative
```

#### Step 4: Anti-Patterns
```markdown
AVOID:
- Traditional bank navy (#003366) + green (#2E7D32)
- Stock photos of diverse people shaking hands
- Corporate jargon ("leverage", "synergy")
- Complex charts without explanation
- Roboto or Arial fonts
- Gamification (coins, badges for spending)
- Overly casual tone ("yolo into crypto")
```

### Final Aesthetic Prompt
```markdown
FINTECH CONSUMER APP - "Clean Confidence"

Style: Modern minimalism inspired by Stripe/Wise - professional but approachable

Typography:
- Inter Display (600, 700) for headings
- Inter (400, 500) for body text
- JetBrains Mono (500) for financial numbers

Colors:
- Indigo #6366F1 (primary brand)
- Emerald #10B981 (positive/growth)
- Amber #F59E0B (highlights/warnings)
- Near-black #111827 (text)
- White #FFFFFF (background)

Motion:
- Fast transitions (200ms)
- Micro-interactions on financial actions
- Purpose: Feedback, not decoration

Layout:
- 8px spacing grid, generous whitespace
- 8px border radius throughout
- Subtle shadows for depth
- Clear visual hierarchy

Background:
- Clean white primary
- Subtle gradient accents (indigo → transparent)
- NO busy patterns or textures

AVOID:
- Corporate bank navy/green palette
- Stock photography
- Financial jargon without explanation
- Roboto/Arial fonts
- Gamification mechanics
- Overly complex data visualizations
```

**Usage:**
```
"Create a landing page for [fintech app] using this aesthetic:
[paste prompt above]"
```

---

## Framework Shortcuts

### If you're stuck at any step:

**Step 1 unclear?** → Look at 3 competitors, note what emotion their design evokes

**Step 2 no aesthetic idea?** → Browse [reference-library.md](reference-library.md) for movements that match Step 1 emotion

**Step 3 can't pick colors?** → Use competitor moodboard analysis ([moodboard-guide.md](moodboard-guide.md))

**Step 4 don't know what to avoid?** → List the top 3 competitors' design choices

---

## Next Steps

1. **Try the framework** with a current project
2. **Build a moodboard** based on Step 2 references → Use [moodboard-guide.md](moodboard-guide.md)
3. **Use a template** if your product matches a category → See [prompt-templates.md](prompt-templates.md)
4. **See worked examples** → Review [theme-examples.md](theme-examples.md)

---

## Quick Decision Tree

```
Do you have visual examples you love?
├─ YES → Skip to moodboard-guide.md
└─ NO → Use this framework
    │
    ├─ Know the emotion you want?
    │  ├─ YES → Jump to Step 2 (Aesthetic Anchor)
    │  └─ NO → Start at Step 1 (Product Context)
    │
    └─ Tight deadline?
       └─ YES → Use prompt-templates.md (pre-built)
```

---

**Remember:** The framework is a tool, not a rule. Skip steps if you have clarity. Return to previous steps if results don't feel right.
