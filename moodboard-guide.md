# Moodboard Analysis Guide

A complete guide to curating visual inspirations and extracting design DNA systematically.

---

## What is a Moodboard?

A **curated collection of 3-7 visual examples** that share a common aesthetic or vibe.

### Purpose
- Communicate visual direction without design vocabulary
- Extract concrete patterns from inspirations
- Align teams on aesthetic before building
- Create reusable design tokens from real examples

### What Makes a Good Moodboard?

✅ **Cohesive style** (examples share common threads)
✅ **Diverse sources** (mix concepts + real products)
✅ **Aspirational + realistic** (where you want to go + what's achievable)
✅ **3-7 examples** (enough patterns, not overwhelming)

❌ **Random collection** (no common thread)
❌ **Single source** (just Dribbble or just competitors)
❌ **Too many** (10+ examples dilute focus)
❌ **Conflicting styles** (brutalism + wabi-sabi doesn't work)

---

## How to Curate a Moodboard

### Step 1: Define Your Search Criteria

Answer these questions first:

1. **What emotion are you targeting?**
   - Calm, energetic, professional, playful, trustworthy, creative?

2. **What's your product category?**
   - SaaS, consumer app, content site, e-commerce, portfolio?

3. **Who are your aspirational competitors?**
   - Not just direct competitors, but products with the vibe you want

4. **What aesthetic movements resonate?**
   - Review [reference-library.md](reference-library.md) for inspiration

### Step 2: Source Your Examples

**Where to find good examples:**

#### Design Portfolios
- **Dribbble** - High-quality concepts (may not be production-ready)
- **Behance** - Full case studies with context
- **Awwwards** - Award-winning sites (high production value)
- **SiteInspire** - Real websites by category

#### Real Products
- **Product Hunt** - New products with modern design
- **Competitor analysis** - Direct competitors' sites/apps
- **Adjacent categories** - Similar vibes, different domains

#### Curated Collections
- **Godly** - Modern website design inspiration
- **Lapa Ninja** - Landing page examples
- **Land-book** - Website gallery by category

### Step 3: Select Your Examples

**Selection criteria:**

For each potential example, ask:
- ✅ Does this evoke the emotion I want?
- ✅ Is the quality level achievable for my project?
- ✅ Does it share visual DNA with my other selections?
- ✅ Would my target audience respond positively to this?

**Aim for variety within cohesion:**
- 2-3 direct competitors (reality check)
- 2-3 aspirational references (where you want to go)
- 1-2 unexpected inspirations (unique angle)

### Example Moodboard Sets

#### Meditation App
```
1. calm.com - Calm backgrounds, soft colors
2. headspace.com - Friendly but minimal
3. [Dribbble meditation concept] - Modern wabi-sabi
4. Japanese tea house photo - Physical inspiration
5. insight timer app - Clean, focused
```

#### Fintech App
```
1. stripe.com - Clean confidence
2. mercury.com - Modern banking
3. wise.com - Friendly professionalism
4. [Behance fintech dashboard] - Data visualization
5. revolut.com - Bold but trustworthy
```

#### Developer Tool
```
1. linear.app - Brutalist functionality
2. raycast.com - Dark mode excellence
3. vercel.com - Clean technical
4. [GitHub CLI docs] - Terminal aesthetic
5. arc.net - Modern power tool
```

---

## What Claude Analyzes

When you share a moodboard, here's what gets extracted:

### 1. Color Palette Analysis

**What I look for:**
- Dominant colors (primary brand colors)
- Supporting colors (backgrounds, accents)
- Color relationships (complementary, analogous, triadic)
- Mood (warm/cool, vibrant/muted, high/low contrast)

**Output format:**
```markdown
COLORS EXTRACTED:

Primary: #6366F1 (indigo - appears in 4/5 examples)
Secondary: #10B981 (emerald - accent in 3/5)
Text: #111827 (near-black - consistent across all)
Background: #FFFFFF (white - 4/5) + #F9FAFB (subtle gray - 1/5)

Color Mood: Professional but modern, high contrast, trustworthy
Palette Type: Limited (3-4 colors), not rainbow
Temperature: Neutral to cool (blues/greens dominate)
```

### 2. Typography Patterns

**What I look for:**
- Font categories (serif, sans-serif, monospace, display)
- Weight distribution (light headings vs bold, or inverse)
- Size hierarchy (how much contrast between h1 → body)
- Letter spacing patterns (tight, normal, spacious)
- Line height (compact vs airy)

**Output format:**
```markdown
TYPOGRAPHY EXTRACTED:

Heading Style: Sans-serif, medium-bold weights (500-700)
Body Style: Same sans-serif family, regular weight (400)
Font Examples: Inter (3/5), similar geometric sans
Accent/Code: Monospace in 2/5 examples (JetBrains Mono)

Hierarchy: Strong (48px headings → 16px body = 3:1 ratio)
Weight Contrast: Moderate (600 vs 400)
Letter Spacing: Normal to slightly tight (-0.02em headings)
Line Height: Generous (1.6-1.8 for body)
```

### 3. Spacing & Layout

**What I look for:**
- Whitespace density (tight vs airy)
- Grid system (visible structure or organic flow)
- Alignment patterns (left-align, centered, asymmetric)
- Section spacing (how much gap between major sections)
- Component padding (internal spacing within cards/buttons)

**Output format:**
```markdown
SPACING EXTRACTED:

Whitespace Density: Very airy (generous margins)
Grid System: 12-column visible in 4/5 examples
Base Unit: 8px (spacing increments by 8)
Section Gaps: 64-96px between major sections
Component Padding: 16-24px internal padding

Alignment: Left-aligned dominant (4/5)
Layout Flow: Vertical, single-column hero (5/5)
```

### 4. Visual Elements

**What I look for:**
- Textures (gradients, noise, grain, flat)
- Shapes (geometric, organic, mixed)
- Borders (presence, thickness, color)
- Shadows (subtle/bold, blur radius, offset)
- Icons (style, weight, usage)
- Images (photography style, illustrations, none)

**Output format:**
```markdown
VISUAL ELEMENTS EXTRACTED:

Textures: Minimal (3/5 flat colors, 2/5 subtle gradients)
Shapes: Geometric, rounded corners (8-16px radius)
Borders: Rare (only for input fields/cards)
Shadows: Subtle (0-4px blur, low opacity)

Icons: Line icons (2px stroke), minimal style
Images: Product screenshots (not stock photos)
Decoration: Very minimal (functional only)
```

### 5. Motion Philosophy

**What I look for (if animated examples):**
- Speed (fast/snappy vs slow/smooth)
- Easing (linear, ease-in-out, spring, custom)
- Purpose (functional feedback vs decorative flair)
- Frequency (every interaction vs key moments)

**Output format:**
```markdown
MOTION EXTRACTED:

Speed: Fast (150-200ms transitions)
Easing: Ease-in-out (smooth, not bouncy)
Purpose: Functional feedback (hover states, loading)
Frequency: Minimal (not every element animated)

Style: Micro-interactions only (no page transitions)
Direction: Fade + slight movement (not aggressive)
```

### 6. Common Threads Synthesis

**What I look for:**
- Unifying aesthetic movement
- Shared design philosophy
- Emotional resonance
- What makes the examples feel cohesive

**Output format:**
```markdown
COMMON THREADS:

Aesthetic Movement: Modern SaaS Minimalism
Philosophy: "Clean confidence" - professional but approachable
Emotion: Trustworthy, modern, not intimidating
Cohesion: All examples balance professionalism with warmth

Key Pattern: Generous whitespace + limited color palette + subtle shadows
Differentiator: No generic stock imagery, real product screenshots
```

---

## How to Share Your Moodboard

### Format 1: URL List (Easiest)

```
Analyze this moodboard for [product name]:

1. https://stripe.com
2. https://linear.app
3. https://dribbble.com/shots/[example]
4. https://www.awwwards.com/sites/[example]
5. https://mercury.com

Extract design tokens and create aesthetic prompt.
```

### Format 2: Screenshots (Detailed)

1. Take screenshots of each example
2. Save them descriptively (e.g., `stripe-homepage.png`, `linear-dashboard.png`)
3. Share file paths with Claude:

```
Analyze these moodboard images for [product]:
- /path/to/stripe-homepage.png
- /path/to/linear-dashboard.png
- /path/to/dribbble-concept.png

Extract colors, typography, spacing patterns.
```

### Format 3: Descriptions (No Visuals Available)

```
Analyze this moodboard for [product]:

1. Stripe homepage
   - Very minimal, lots of whitespace
   - Purple accent color
   - Clean sans-serif typography

2. Linear app
   - Dark mode, high contrast
   - Brutalist functionality
   - Keyboard-first design

3. [etc.]

Extract common design DNA.
```

### What to Include

**Essential:**
- Product context (what you're designing)
- 3-7 reference URLs or screenshots
- Request for analysis ("Extract design tokens")

**Helpful but optional:**
- Why you chose each example
- What specifically you like about them
- Constraints (mobile-first, dark mode, etc.)
- Anti-patterns to avoid

---

## Claude's Analysis Process

### Step 1: Individual Example Review

For each example, I analyze:
- Primary colors (hex extraction if image)
- Typography choices (font identification)
- Spacing patterns (visual measurement)
- Layout structure (grid analysis)
- Visual style (texture, shadows, borders)

### Step 2: Cross-Reference Patterns

I look for:
- Colors appearing in 3+ examples → likely core palette
- Typography patterns (serif vs sans, weights)
- Common spacing scale (8px grid, 4px grid, etc.)
- Shared visual elements (shadows, radius, etc.)

### Step 3: Synthesize Common DNA

I identify:
- Unifying aesthetic movement
- Emotional resonance
- Design philosophy
- What makes examples cohesive (or conflicts if present)

### Step 4: Generate Design Tokens

I output:
- Color palette (3-5 colors with hex codes)
- Typography recommendations (2 fonts + weights)
- Spacing scale (based on observed patterns)
- Visual style keywords
- Radius/shadow values
- Motion guidance (if applicable)

### Step 5: Create Aesthetic Prompt

I compile everything into a **ready-to-use prompt**:
- Style description
- Complete token list
- Layout guidance
- Background/texture recommendations
- Explicit avoid list

---

## Moodboard Analysis Examples

### Example 1: Meditation App Moodboard

**User shares:**
```
Moodboard for meditation app:
1. calm.com
2. headspace.com
3. https://dribbble.com/shots/[wabi-sabi-concept]
4. [Japanese tea room photo]
5. insight timer app
```

**Claude's analysis:**

```markdown
MOODBOARD ANALYSIS: MEDITATION APP
===================================

INDIVIDUAL OBSERVATIONS:

1. Calm.com
   - Colors: Soft blues (#5B9FED), warm neutrals
   - Typography: Clean sans-serif, generous spacing
   - Visual: Nature photography, calming imagery
   - Layout: Centered, spacious

2. Headspace.com
   - Colors: Orange accent (#FF6B47), cream backgrounds
   - Typography: Friendly rounded sans
   - Visual: Custom illustrations, playful
   - Layout: Asymmetric but balanced

3. Dribbble Wabi-sabi Concept
   - Colors: Earth tones (#D4C5B0, #8B7355)
   - Typography: Serif headings, elegant
   - Visual: Organic textures, asymmetry
   - Layout: Minimal, lots of whitespace

4. Japanese Tea Room
   - Colors: Natural wood, paper white, deep greens
   - Visual: Natural materials, imperfection
   - Philosophy: Wabi-sabi (simplicity, natural)

5. Insight Timer
   - Colors: Deep purples, blacks (dark mode)
   - Typography: Clean, modern sans
   - Visual: Minimal decoration
   - Layout: Functional, focused

COMMON THREADS:

Aesthetic: Split between "Playful minimal" (Calm, Headspace) and "Wabi-sabi serene" (Dribbble, Tea Room)

Conflict Detected: Headspace's playful orange vs Tea Room's natural serenity
Recommendation: Choose one direction:
  - Path A: Playful Calm (Calm + Headspace style)
  - Path B: Wabi-sabi Serene (Dribbble + Tea Room style)

Assuming Path B (Wabi-sabi):

EXTRACTED DESIGN TOKENS:

Colors:
- Warm sand #E7D7C1 (primary background)
- Deep indigo #2D3047 (text, contemplation)
- Soft coral #F26B5E (gentle accent)
- Off-white #F5EFE6 (light backgrounds)

Typography:
- Headings: Crimson Pro (300, 400, 600) - serif, classical
- Body: Satoshi (400, 500) - modern sans, warm
- Avoid: Rounded playful fonts (conflicts with serene)

Spacing:
- Very generous (48-96px section gaps)
- 8px base grid
- Airy layouts, single column focus

Visual Style:
- Organic textures (rice paper, subtle noise)
- Minimal borders (whitespace separation)
- Soft shadows (0-4px blur, very subtle)
- Asymmetric layouts (imperfection)

Motion:
- Slow, calming (6s breathing animations)
- Smooth transitions (300ms+)
- Purpose: Reinforce calm, not distract

AESTHETIC PROMPT:

Style: Wabi-sabi warm minimalism - natural, imperfect, serene

Typography:
- Crimson Pro (300, 400, 600) for headings
- Satoshi (400, 500) for body

Colors:
- Warm sand #E7D7C1 (primary)
- Deep indigo #2D3047 (text)
- Soft coral #F26B5E (accent)
- Off-white #F5EFE6 (backgrounds)

Motion:
- 6-second breathing cycle animations
- Gentle parallax (0.3x speed)
- 300ms+ smooth transitions

Background:
- Rice paper texture (subtle SVG noise)
- Organic brush stroke watermarks
- NO busy patterns, NO stock photos

Layout:
- Generous whitespace (48-96px gaps)
- Asymmetric but balanced
- Single-column focus

AVOID:
- Playful orange/bright colors
- Rounded bubbly fonts
- Gamification UI
- Busy meditation clichés (lotus, chakras)
- Corporate cold blues
```

### Example 2: Developer Tool Moodboard

**User shares:**
```
Moodboard for developer CLI tool:
1. linear.app
2. raycast.com
3. vercel.com
4. github.com/cli
```

**Claude's analysis:**

```markdown
MOODBOARD ANALYSIS: DEVELOPER TOOL
====================================

COMMON THREADS:

Aesthetic: Brutalist Functionality - dark mode, minimal decoration, keyboard-first

ALL examples share:
- Dark themes (black or near-black backgrounds)
- High contrast (white text on dark)
- Monospace fonts for code/data
- Minimal shadows (or none)
- Purple accents (Linear, Raycast) or neutral (Vercel, GitHub)

EXTRACTED DESIGN TOKENS:

Colors:
- Background: #000000 (pure black) or #0A0A0A (near-black)
- Text: #FFFFFF (white) or #E5E5E5 (off-white)
- Accent: #6366F1 (purple - 3/4 examples)
- Secondary: #52525B (zinc gray - borders, subtle elements)

Typography:
- Headings: Inter (600, 700) - clean, modern sans
- Body: Inter (400, 500) - same family consistency
- Code: JetBrains Mono (400, 500) - monospace for technical

Spacing:
- Tight to normal (16-32px gaps, not airy)
- 4px base grid (tighter than typical 8px)
- Compact UI (information density)

Visual Style:
- NO shadows (flat design)
- Sharp corners (0-4px radius max)
- Minimal borders (high contrast separation)
- Grid-based layouts (structured)

Motion:
- Very fast (100-150ms)
- Instant feedback for keyboard actions
- NO decorative animations
- Functional transitions only

AESTHETIC PROMPT:

Style: Brutalist Dark Mode - high contrast, keyboard-first, minimal

Typography:
- Inter (600, 700) for headings
- Inter (400, 500) for body
- JetBrains Mono (400, 500) for code/data

Colors:
- Pure black #000000 (background)
- White #FFFFFF (text)
- Purple #6366F1 (accent/interactive)
- Zinc #52525B (borders/subtle)

Motion:
- 100-150ms instant transitions
- Keyboard shortcut feedback
- NO decorative motion

Background:
- Solid black (no textures)
- Subtle grid patterns (optional, very faint)

Layout:
- Dense information (respect screen space)
- Keyboard navigation visual indicators
- Grid-based structure

AVOID:
- Light mode (developers prefer dark)
- Rounded bubbly UI
- Slow animations
- Decorative elements
- Colorful playful accents
- Sans-monospace for code
```

---

## Common Moodboard Mistakes

### Mistake 1: Conflicting Aesthetics

❌ **Problem:**
```
Moodboard includes:
- Apple.com (minimalist, serene)
- Dribbble Y2K concept (maximalist, chaotic)
- Swiss poster (structured, grid-based)
```

✅ **Solution:** Pick ONE aesthetic direction. If you love multiple styles, create separate moodboards and choose later.

### Mistake 2: Too Many Examples

❌ **Problem:** 15 different website screenshots
✅ **Solution:** Limit to 3-7. More examples = diluted patterns = generic output.

### Mistake 3: Only Competitors

❌ **Problem:** Moodboard is only direct competitors
✅ **Solution:** Add aspirational references from adjacent categories or different industries with similar vibe.

### Mistake 4: Only Dribbble Concepts

❌ **Problem:** All examples are unrealistic concepts
✅ **Solution:** Mix 50% real products (production-ready) + 50% aspirational concepts.

### Mistake 5: No Context Provided

❌ **Problem:** Just sharing URLs with no explanation
✅ **Better:** "Moodboard for meditation app targeting busy professionals - looking for calm but not clinical:"

---

## Iterating on Moodboard Analysis

### If the output doesn't feel right:

**Option 1: Refine Selection**
- Remove examples that don't fit
- Add new examples closer to desired vibe
- Request re-analysis

**Option 2: Adjust Specific Tokens**
- "Can we make the yellow warmer?"
- "Can we try a serif font instead?"
- "More spacing - make it airier"

**Option 3: Hybrid Approach**
- "Use moodboard colors but with serif typography"
- "Combine wabi-sabi textures with brutalist layout"

**Option 4: Start Over**
- If fundamentally wrong direction, build new moodboard
- Often faster than incremental adjustments

---

## Moodboard Templates by Category

### SaaS Product
```
Recommended:
- 2 modern SaaS leaders (Linear, Notion, etc.)
- 1 traditional competitor
- 1 Dribbble concept (aspirational)
- 1 unique inspiration (non-tech)
```

### Consumer App
```
Recommended:
- 1-2 top apps in category
- 1-2 apps with great design (different category)
- 1 Dribbble/Behance concept
- 1 physical/cultural inspiration
```

### Content/Editorial
```
Recommended:
- 2 editorial sites (NYT, Medium, etc.)
- 1 magazine design
- 1 typography-focused site
- 1 modern take (Substack, Ghost themes)
```

---

## Next Steps

1. **Curate your first moodboard** (3-5 examples)
2. **Share with Claude** using Format 1, 2, or 3
3. **Review extracted tokens** - do they match your expectation?
4. **Iterate if needed** (refine examples or adjust tokens)
5. **Save aesthetic prompt** for reuse across project

---

## Quick Reference

```
GOOD MOODBOARD CHECKLIST:
☑ 3-7 examples (not more)
☑ Cohesive style (shared visual DNA)
☑ Mix real + aspirational
☑ Context provided (product type, emotion)
☑ Specific URLs or clear descriptions

ANALYSIS OUTPUTS:
✓ Color palette (3-5 colors + hex)
✓ Typography (2 fonts + weights)
✓ Spacing scale
✓ Visual style keywords
✓ Motion guidance
✓ Avoid list
✓ Complete aesthetic prompt
```

---

**Pro tip:** Save your successful moodboard analyses. Build a personal library of "Product Type → Moodboard → Aesthetic Prompt" for future projects.
