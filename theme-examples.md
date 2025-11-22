# Design Theme Examples

Complete worked examples showing the full workflow from product context → moodboard → analysis → aesthetic prompt → implementation.

---

## How to Use These Examples

1. **Find similar product** to what you're building
2. **Review complete workflow** to see methodology
3. **Adapt moodboard** to your specific needs
4. **Customize final prompt** with your brand specifics

---

## Example 1: Meditation App (Kokoro)

### Product Context

**Product:** Minimalist meditation app focused on breath work, targeting beginners who find Headspace too busy

**Emotion:** Calm, grounded, present (not performative or gamified)

**Audience:** Design-conscious 25-40 year olds who value craft, read newsletters like Dense Discovery, overwhelmed by life

**Anti-pattern:** Corporate wellness programs, gamification anxiety, purple/pink meditation clichés, clinical coldness

### Framework Application

#### Step 1: Product Context ✓
Already defined above.

#### Step 2: Aesthetic Anchor
**Chosen aesthetic:** Wabi-sabi warm minimalism

**Why it works:**
- Wabi-sabi embraces imperfection and simplicity (meditation values)
- Warm minimalism = calming without being cold/clinical
- Japanese influence = authentic (meditation origins)
- Avoids Western "wellness" clichés

**Physical space analogy:** "If this app were a space, it would be a Japanese tea room - natural materials, imperfect beauty, quiet presence"

#### Step 3: Moodboard Curation

**Moodboard sources:**
1. **calm.com** - Soft backgrounds, natural imagery
2. **headspace.com** - Simplified (but avoiding orange/playful)
3. **[Dribbble: Wabi-sabi meditation concept]** - Earth tones, organic textures
4. **Japanese tea room photography** - Physical inspiration
5. **insight timer app** - Minimal functional design

**What to look for:**
- Warm earth tones (not cold blues)
- Serif typography (classical, timeless)
- Organic textures (rice paper, natural materials)
- Generous whitespace
- Asymmetric layouts (wabi-sabi imperfection)

### Moodboard Analysis

#### Individual Observations

**1. Calm.com**
- Colors: Soft blues (#5B9FED), warm neutrals
- Typography: Clean sans-serif, generous line height
- Visual: Nature photography (calming)
- Layout: Centered, spacious

**2. Headspace.com**
- Colors: Orange accent (#FF6B47), cream backgrounds
- Typography: Friendly rounded sans
- Visual: Custom illustrations
- Layout: Asymmetric but balanced

**3. Dribbble Wabi-sabi Concept**
- Colors: Earth tones (#D4C5B0, #8B7355)
- Typography: Serif headings, elegant
- Visual: Organic textures, asymmetry
- Layout: Minimal, extreme whitespace

**4. Japanese Tea Room**
- Colors: Natural wood, paper white, deep greens
- Visual: Natural materials, imperfection
- Philosophy: Wabi-sabi (simplicity, authenticity)

**5. Insight Timer**
- Colors: Deep purples, blacks (dark mode focus)
- Typography: Clean modern sans
- Visual: Minimal decoration
- Layout: Functional, focused

#### Synthesis

**Conflict detected:** Headspace playful orange vs. Tea Room serene naturals

**Decision:** Follow Path B (Wabi-sabi serene) - aligns better with "minimalist breath work" positioning

**Common threads:**
- Generous whitespace across all examples
- Avoid busy patterns/imagery
- Focus on simplicity over features
- Natural/organic vs synthetic/digital

#### Extracted Design Tokens

```markdown
COLORS:
Primary: #E7D7C1 (warm sand - grounding, earth)
Secondary: #2D3047 (deep indigo - contemplation, depth)
Accent: #F26B5E (soft coral - gentle energy, not aggressive)
Text: #2D3047 (indigo - readable warmth)
Background: #F5EFE6 (off-white sand - warm, not clinical white)

TYPOGRAPHY:
Headings: Crimson Pro (300, 400, 600) - serif, classical, timeless
Body: Satoshi (400, 500) - modern sans, approachable warmth
Line height: 1.7-1.8 (airy, easy to read)

SPACING:
Very generous (48-96px section gaps)
8px base grid
Asymmetric layouts (not rigid)

VISUAL STYLE:
Organic textures (rice paper grain, subtle noise)
Minimal borders (whitespace does the separation)
Soft shadows (0-4px blur, very subtle)
Asymmetric balance (wabi-sabi imperfection)

MOTION:
Slow, calming (300-600ms transitions)
6-second breathing cycle animation
Gentle parallax (0.3x scroll speed)
Fade-based transitions (no jarring movements)
```

### Final Aesthetic Prompt

```markdown
KOKORO MEDITATION APP - AESTHETIC PROMPT

Style: Wabi-sabi warm minimalism - natural, imperfect, serene

Typography:
- Crimson Pro (300, 400, 600) for headings - classical, timeless
- Satoshi (400, 500) for body text - modern but warm
- Line height: 1.7-1.8 (generous, breathable)

Colors:
- Warm sand #E7D7C1 (primary background - grounding)
- Deep indigo #2D3047 (text, contemplation)
- Soft coral #F26B5E (accent, gentle energy)
- Off-white sand #F5EFE6 (light backgrounds)

Motion:
- 6-second breathing cycle animations (inhale 3s, exhale 3s)
- Gentle parallax scroll (0.3x speed multiplier)
- 300-600ms smooth transitions (calming pace)
- Fade-based, never jarring

Background:
- Rice paper texture (subtle SVG noise, 3% opacity)
- Organic brush stroke watermarks (blurred gradients)
- NO busy patterns, NO stock meditation imagery
- Natural, hand-crafted feel

Layout:
- Generous whitespace (64-96px section gaps)
- Asymmetric but balanced layouts
- Single-column focus (minimize distractions)
- Soft corners (8-16px radius)
- Minimal shadows (0 2px 12px rgba(0,0,0,0.06))

AVOID:
- Playful bright colors (orange, bright purple)
- Rounded bubbly fonts (too childish)
- Gamification UI (streaks, badges, coins)
- Meditation clichés (lotus flowers, chakras, cosmic imagery)
- Corporate cold blues or clinical white
- Harsh black (#000) on pure white (#FFF)
- Busy patterns or aggressive animations
```

### Implementation Result

**What worked:**
- Breathing circle animation perfectly synced (6s cycle)
- Wabi-sabi asymmetry in feature positioning
- Rice paper texture + brush strokes created organic feel
- Color palette felt warm and grounding (not clinical)
- Typography hierarchy clear and elegant

**Key learnings:**
- Specificity in prompt = distinctive output (avoided generic meditation app look)
- Explicit "AVOID" list prevented clichés (no purple gradients)
- Physical space analogy (tea room) guided all decisions
- Mixing serif headings + sans body = classic + modern

---

## Example 2: Fintech Consumer App

### Product Context

**Product:** Personal finance app for millennials/Gen Z who feel overwhelmed by traditional banking

**Emotion:** Confidence, clarity, empowerment (not anxiety or complexity)

**Audience:** 25-40 who use Notion, read tech newsletters, intimidated by finance jargon

**Anti-pattern:** Corporate bank navy/green, serious tone, complicated charts, jargon

### Moodboard

**Sources:**
1. stripe.com - Clean confidence
2. mercury.com - Modern banking
3. wise.com - Friendly professionalism
4. revolut.com - Bold but approachable
5. monzo.com - Playful trust

### Analysis & Final Prompt

```markdown
FINTECH CONSUMER APP - AESTHETIC PROMPT

Style: Clean confidence - professional but approachable, modern banking

Typography:
- Inter Display (600, 700) for headings - confident modern
- Inter (400, 500) for body text - consistent
- JetBrains Mono (500) for financial numbers - data clarity

Colors:
- Indigo #6366F1 (primary - trustworthy, not corporate navy)
- Emerald #10B981 (success - positive balances, growth)
- Amber #F59E0B (alerts - important info, warnings)
- Near-black #111827 (text - professional)
- White #FFFFFF + subtle gray #F9FAFB

Motion:
- Fast transitions (200ms)
- Smooth number count-ups (transaction animations)
- Micro-feedback on financial actions
- Purpose: Clarity and confidence

Background:
- Clean white base
- Subtle gradient accents (indigo 5% → transparent)
- NO patterns or busy textures
- Data visualization focus

Layout:
- 8px spacing grid, generous whitespace
- Clear visual hierarchy (amounts prominent)
- 8px border radius consistently
- Subtle shadows (0 2px 8px rgba(0,0,0,0.06))
- Numbers/amounts always bold and clear

AVOID:
- Traditional bank navy (#003366) + green
- Stock photos (diverse teams shaking hands)
- Financial jargon without explanation
- Complex unexplained charts
- Gamification for spending (coins, badges)
- Roboto or Arial fonts
- Overly casual tone
```

---

## Example 3: Developer CLI Tool

### Product Context

**Product:** Command-line interface for infrastructure management

**Emotion:** Power, efficiency, focus (not distraction or decoration)

**Audience:** Senior developers, DevOps engineers, keyboard-first power users

**Anti-pattern:** Colorful consumer UI, mouse-driven, slow interactions

### Moodboard

**Sources:**
1. linear.app - Brutalist functionality
2. raycast.com - Dark mode excellence
3. vercel.com - Clean technical
4. github.com/cli - Terminal aesthetic
5. arc.net - Modern power tool

### Analysis & Final Prompt

```markdown
DEVELOPER CLI TOOL - AESTHETIC PROMPT

Style: Brutalist dark mode - high contrast, keyboard-first, functional

Typography:
- Inter (600, 700) for headings - clean technical
- Inter (400, 500) for body UI - consistent
- JetBrains Mono (400, 500) for code/output - monospace clarity

Colors:
- Background: #0A0A0A (near-black dark mode)
- Text: #E5E5E5 (off-white on dark)
- Accent: #8B5CF6 (purple - interactive elements)
- Secondary: #52525B (zinc - borders, subtle)
- Success: #10B981 (emerald - positive feedback)
- Error: #EF4444 (red - clear errors)

Motion:
- Instant (100-150ms max)
- Keyboard shortcut visual feedback
- NO decorative animations
- Functional state changes only

Background:
- Solid black (no textures)
- Optional: Very subtle grid (1% opacity)
- NO gradients (keep stark)
- Terminal-inspired aesthetic

Layout:
- Dense information (respect screen space)
- 4px spacing grid (tighter than consumer)
- Sharp corners (0-2px radius)
- NO shadows (flat high contrast)
- Keyboard nav indicators visible

AVOID:
- Light mode (developers prefer dark)
- Colorful playful UI
- Rounded bubbly elements
- Slow animations
- Decorative visual elements
- Multiple font families
- Mouse-required interactions
```

---

## Comparison Table

| Project | Aesthetic | Primary Color | Typography | Spacing | Key Differentiator |
|---------|-----------|---------------|------------|---------|-------------------|
| Kokoro (Meditation) | Wabi-sabi warm minimalism | Warm sand #E7D7C1 | Crimson Pro + Satoshi | Very generous (64-96px) | Breathing animations, organic textures |
| Fintech Consumer | Clean confidence | Indigo #6366F1 | Inter + JetBrains Mono | Generous (48-64px) | Number-focused, data clarity |
| Developer CLI | Brutalist dark mode | Purple #8B5CF6 on black | Inter + JetBrains Mono | Tight (16-32px) | Keyboard-first, instant feedback |

---

## Pattern Recognition

### When to use Serif vs Sans:

**Serif headings:**
- Products emphasizing tradition, calm, sophistication
- Examples: Meditation (Crimson Pro), Editorial content

**Sans-serif everything:**
- Products emphasizing modern, functional, technical
- Examples: SaaS, developer tools, fintech

**Mix serif + sans:**
- When balancing classic and modern
- Serif for emotion (headings), sans for clarity (body)

### Color Temperature:

**Warm palettes (peach, sand, yellow):**
- Consumer products, wellness, personal
- Examples: Meditation, Pet health, Language learning

**Cool palettes (indigo, teal, purple):**
- Professional products, technical, trustworthy
- Examples: Fintech, Developer tools

**Avoid:** Pure primary colors (red, blue, green) - too generic

### Spacing Philosophy:

**Very generous (64-96px):**
- Wellness, meditation, trust-building
- "We have time, slow down"

**Moderate (32-48px):**
- Consumer apps, balanced approach
- Standard friendly spacing

**Tight (16-32px):**
- Power tools, information density
- Respect professional user's time

---

## Next Steps

1. **Pick the example closest to your project**
2. **Copy the moodboard approach**
3. **Adapt the final prompt** to your brand
4. **Test with Claude** on a landing page or key screen
5. **Iterate** on specific tokens if needed

---

**Remember:** These examples show the complete workflow. You don't need to follow every step rigidly - use what's helpful, skip what's not. The key is **systematic thinking** + **specific prompts** = **distinctive results**.
