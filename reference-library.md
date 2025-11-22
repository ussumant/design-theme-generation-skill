# Design Reference Library

A comprehensive knowledge base of design movements, color psychology, typography pairing rules, and motion patterns.

---

## Table of Contents

1. [Design Movements](#design-movements)
2. [Color Psychology](#color-psychology)
3. [Typography Pairing Rules](#typography-pairing-rules)
4. [Motion & Animation Patterns](#motion--animation-patterns)
5. [Spacing Systems](#spacing-systems)

---

## Design Movements

### 1. Brutalism

**Core principle:** Raw, functional, anti-decorative

**Visual characteristics:**
- Monospace typography
- High contrast (black/white)
- Sharp corners (0px radius)
- NO shadows
- Grid-based layouts
- Exposed structure (visible HTML/wireframes)

**Color palette:**
- Black #000000
- White #FFFFFF
- Terminal green #00FF00
- System red #FF0000

**Typography:**
- IBM Plex Mono
- Roboto Mono
- Courier New
- System monospace

**When to use:**
- Developer tools
- Art/culture sites
- Intentionally raw products
- Anti-establishment brands

**Examples:** Craigslist (unintentional), Bloomberg.com (terminal aesthetic), many developer tool docs

---

### 2. Swiss International Style

**Core principle:** Grid-based clarity, objective communication

**Visual characteristics:**
- Strict grid system (often asymmetric)
- Sans-serif typography (Helvetica)
- Mathematical spacing
- Flush left, ragged right text
- Limited color (often 1-2 colors)

**Color palette:**
- Black #000000
- White #FFFFFF
- Single accent (often red #DC2626)
- Neutral grays

**Typography:**
- Helvetica (classic)
- Neue Haas Grotesk (modern)
- Akzidenz-Grotesk
- Inter (digital equivalent)

**When to use:**
- Professional services
- Editorial content
- Brands emphasizing clarity
- Corporate identity

**Examples:** Many Swiss poster designs, minimalist corporate sites, museum websites

---

### 3. Wabi-Sabi (Japanese Aesthetics)

**Core principle:** Beauty in imperfection, natural simplicity

**Visual characteristics:**
- Organic textures (paper, wood grain)
- Asymmetric layouts
- Earth tones
- Natural imagery
- Generous whitespace
- Imperfect edges

**Color palette:**
- Warm sand #E7D7C1
- Clay brown #8B7355
- Deep indigo #2D3047
- Soft greens #52B788
- Natural wood tones

**Typography:**
- Serif for elegance (Crimson Pro, Lora)
- Modern sans for readability (Satoshi, Inter)
- Generous line height (1.7-1.8)

**When to use:**
- Wellness/meditation
- Artisanal products
- Natural/organic brands
- Minimal lifestyle products

**Examples:** Muji, Japanese tea ceremony sites, modern minimalist brands

---

### 4. Memphis Design / Neo-Memphis

**Core principle:** Postmodern playfulness, geometric chaos with order

**Visual characteristics:**
- Bold geometric shapes
- Bright colors (not primary red/blue/yellow)
- Asymmetric layouts
- Patterns and textures
- Mixed typography
- 80s revival energy

**Color palette:**
- Electric purple #7C3AED
- Sunshine yellow #FCD34D
- Hot pink #F472B6
- Teal #14B8A6
- Coral #F26B5E

**Typography:**
- Geometric sans (Space Grotesk, Circular)
- Mix weights dramatically
- Occasional display fonts

**When to use:**
- Creative/design tools
- Youth-oriented brands
- Music/entertainment
- Playful consumer apps

**Examples:** Spotify (elements), modern design agencies, creative portfolios

---

### 5. Glassmorphism

**Core principle:** Translucent frosted glass layers, depth through blur

**Visual characteristics:**
- Translucent backgrounds (rgba with alpha)
- Backdrop blur (10-40px)
- Subtle borders (1px white 20% opacity)
- Layered depth
- Light, airy feel

**Color palette:**
- Soft whites/grays (with transparency)
- Pastel gradients
- Background: Often colorful gradients

**CSS example:**
```css
background: rgba(255, 255, 255, 0.1);
backdrop-filter: blur(10px);
border: 1px solid rgba(255, 255, 255, 0.2);
```

**When to use:**
- Modern SaaS products
- Dashboards
- Mobile apps
- Premium products

**Examples:** macOS Big Sur UI, Windows 11, modern web apps

---

### 6. Bauhaus

**Core principle:** Form follows function, geometric reduction

**Visual characteristics:**
- Primary colors (red, blue, yellow) + black
- Geometric shapes (circle, square, triangle)
- Sans-serif typography
- Asymmetric balance
- Functional purpose for every element

**Color palette:**
- Primary red #DC2626
- Primary blue #2563EB
- Primary yellow #FBBF24
- Black #000000
- White #FFFFFF

**Typography:**
- Futura
- DIN
- Geometric sans-serif
- Often all caps

**When to use:**
- Architecture/design
- Modernist brands
- Educational institutions
- Functional products

**Examples:** Bauhaus museum sites, modernist architecture firms

---

### 7. Y2K / Frutiger Aero

**Core principle:** Optimistic futurism, glassy UI, early 2000s digital aesthetic

**Visual characteristics:**
- Glossy surfaces
- Aqua/water imagery
- Transparent UI elements
- Bright blues and greens
- Soft shadows and glows
- Bubbly fonts

**Color palette:**
- Aqua blue #22D3EE
- Lime green #84CC16
- Sky blue #38BDF8
- White #FFFFFF
- Silver gradients

**Typography:**
- Rounded sans (Rounded)
- Glossy effects on text
- Bright colors

**When to use:**
- Nostalgic products
- Gaming/entertainment
- Retro-future brands
- Gen Z targeting

**Examples:** Windows Vista aesthetic, early iOS, frutiger aero design era

---

### 8. Modern SaaS Minimalism

**Core principle:** Clean, functional, approachable professionalism (Linear, Notion, Stripe style)

**Visual characteristics:**
- Generous whitespace
- Limited color palette (1 primary + neutrals)
- Subtle shadows
- 8px border radius
- Consistent spacing grid
- Sans-serif typography

**Color palette:**
- Indigo/purple #6366F1
- Neutrals (near-black #111827, grays, white #FFFFFF)
- Green for success #10B981
- Amber for alerts #F59E0B

**Typography:**
- Inter (most common)
- System fonts
- Medium-bold headings (600-700)

**When to use:**
- B2B SaaS
- Productivity tools
- Professional platforms
- Enterprise software

**Examples:** Linear.app, Notion, Stripe, Vercel, many modern startups

---

### 9. Vaporwave

**Core principle:** 80s/90s internet nostalgia, neon cyberpunk

**Visual characteristics:**
- Neon gradients (pink → purple → blue)
- Retro computer graphics
- Glitch effects
- Classical sculptures + digital
- Japanese text overlays
- Grid floors

**Color palette:**
- Neon pink #FF00FF
- Cyan #00FFFF
- Purple #9333EA
- Dark backgrounds #0A0A0A

**Typography:**
- OCR-A (computer font)
- Wide stretched fonts
- Neon glows on text

**When to use:**
- Music/art projects
- Cyberpunk aesthetics
- Retro gaming
- Experimental brands

**Examples:** Vaporwave album art, cyberpunk games, neon-themed sites

---

### 10. Organic/Natural Design

**Core principle:** Biophilic design, connection to nature

**Visual characteristics:**
- Natural photography
- Earth tones
- Organic shapes (blobs, curves)
- Texture (wood, stone, plants)
- Generous whitespace
- Soft shadows

**Color palette:**
- Forest green #064E3B
- Earth brown #78350F
- Sand beige #E7D7C1
- Stone gray #78716C
- Sky blue #0284C7

**Typography:**
- Serif for warmth (Lora, Merriweather)
- Friendly sans (Inter, Satoshi)

**When to use:**
- Outdoor/nature brands
- Sustainable products
- Wellness/health
- Organic/natural products

**Examples:** Patagonia, outdoor brands, eco-friendly companies

---

## Color Psychology

### Primary Colors & Emotions

#### Red (#DC2626 - #EF4444)
**Emotion:** Energy, urgency, passion, danger
**Use for:** CTAs, alerts, food/restaurants, energy brands
**Avoid for:** Healthcare (too aggressive), finance (risky)
**Pairs well with:** Black, white, yellow accents

#### Blue (#2563EB - #3B82F6)
**Emotion:** Trust, calm, professional, stable
**Use for:** Finance, healthcare, corporate, tech
**Avoid for:** Food (suppresses appetite), creative brands (too corporate)
**Pairs well with:** White, gray, orange accents
**Warning:** #3B82F6 is overused in SaaS (avoid if possible)

#### Yellow (#FBBF24 - #FCD34D)
**Emotion:** Optimism, joy, warning, energy
**Use for:** Highlights, accents, children's products, happy brands
**Avoid for:** Luxury (too casual), serious topics
**Pairs well with:** Purple, navy, black

#### Green (#10B981 - #059669)
**Emotion:** Growth, health, nature, success
**Use for:** Wellness, finance (profit), eco brands, success states
**Avoid for:** Pure green can feel sterile
**Pairs well with:** Earth tones, white, dark gray

---

### Secondary Colors

#### Purple (#7C3AED - #9333EA)
**Emotion:** Creativity, luxury, spirituality, modern tech
**Use for:** Creative tools, premium products, tech brands
**Pairs well with:** Pink, yellow, white
**Modern alternative to:** Generic blue

#### Orange (#F97316 - #FB923C)
**Emotion:** Friendly, energetic, affordable, approachable
**Use for:** Social platforms, calls-to-action, consumer brands
**Avoid for:** Luxury (too casual), serious finance
**Pairs well with:** Blue, teal, cream

#### Pink (#EC4899 - #F472B6)
**Emotion:** Playful, feminine, modern, youthful
**Use for:** Beauty, fashion, creative, youth brands
**Modern use:** Hot pink for energy (not just feminine)
**Pairs well with:** Purple, yellow, black

#### Teal (#14B8A6 - #0D9488)
**Emotion:** Sophisticated, calm, medical, trustworthy
**Use for:** Healthcare, wellness, modern professional
**Pairs well with:** Peach, cream, dark gray
**Alternative to:** Cold medical blue

---

### Neutral Colors

#### Black (#000000 - #0A0A0A)
**Emotion:** Premium, bold, modern, powerful
**Use for:** Luxury brands, minimalist products, text
**Note:** Pure black can be harsh; use #111827 (near-black) for text
**Pairs well with:** Everything, especially white, gold

#### White (#FFFFFF)
**Emotion:** Clean, pure, spacious, minimal
**Use for:** Backgrounds, simplicity, medical
**Note:** Pure white can be stark; use #FAFAFA or #F9FAFB for softer feel
**Pairs well with:** Everything

#### Gray (#6B7280 - #9CA3AF)
**Emotion:** Neutral, professional, sophisticated, boring
**Use for:** Secondary text, borders, backgrounds
**Tip:** Warm grays (slight brown) vs cool grays (slight blue) change feel
**Avoid:** Too much gray = dull

---

### Color Temperature Impact

**Warm Palettes** (reds, oranges, yellows, warm browns)
- **Emotion:** Friendly, energetic, approachable, cozy
- **Use for:** Consumer products, food, social, wellness
- **Examples:** Sunset tones, earth tones, autumn colors

**Cool Palettes** (blues, greens, purples, cool grays)
- **Emotion:** Professional, calm, trustworthy, serious
- **Use for:** Corporate, finance, healthcare, tech
- **Examples:** Ocean tones, sky blues, forest greens

**Mixing temperatures:**
- Warm + cool = balanced (e.g., warm sand + cool indigo)
- Stay within temperature for cohesion
- Use opposite temp as small accent only

---

### Color Combinations That Work

**Monochromatic** (variations of one hue)
- Example: Light purple #C4B5FD → Medium #7C3AED → Dark #5B21B6
- Pro: Very cohesive, easy to execute
- Con: Can be boring without texture/typography variety

**Analogous** (adjacent on color wheel)
- Example: Yellow #FBBF24 → Orange #F97316 → Red #DC2626
- Pro: Harmonious, natural feeling
- Con: Low contrast, need neutral to balance

**Complementary** (opposite on color wheel)
- Example: Purple #7C3AED + Yellow #FBBF24
- Pro: High energy, vibrant, attention-grabbing
- Con: Can be overwhelming if overused

**Triadic** (three colors evenly spaced)
- Example: Red + Yellow + Blue (primary)
- Pro: Balanced, energetic
- Con: Hard to execute without looking childish

**Split-complementary** (base + two adjacent to complement)
- Example: Blue #2563EB + Orange #F97316 + Yellow #FBBF24
- Pro: Vibrant but more nuanced than complementary
- Con: Requires careful balance

**Recommended for digital products:**
- 1 primary color (brand)
- 2-3 neutrals (text, backgrounds, borders)
- 1-2 accent colors (CTAs, highlights)
- Semantic colors (green = success, red = error, amber = warning)

---

## Typography Pairing Rules

### Rule 1: Contrast is Key

**Serif + Sans combination:**
- Serif headings + Sans body (classic, sophisticated)
- Sans headings + Serif body (modern editorial)

**Examples:**
```
Playfair Display (serif heading) + Inter (sans body)
Space Grotesk (sans heading) + Crimson Pro (serif body)
```

**Why it works:** Visual contrast creates hierarchy

---

### Rule 2: Same Family is Safe

**Use one font family with varied weights:**
- Inter (300, 400, 500, 600, 700)
- Avoids font clash
- Very cohesive look

**When to use:**
- SaaS products (professionalism)
- Minimal products (simplicity)
- When you want consistency over variety

**Examples:**
- Inter only (Linear, Notion)
- Roboto only (Material Design)

---

### Rule 3: Display + Workhorse

**Pair decorative display font with neutral readable body:**
- Display for headlines (personality)
- Neutral for body (readability)

**Examples:**
```
Fraunces (display serif) + Inter (neutral sans)
Bebas Neue (bold display) + Lato (friendly sans)
```

**When to use:**
- Landing pages (impact)
- Marketing materials
- When you need personality + readability

---

### Rule 4: Geometric + Humanist

**Pair geometric sans with humanist sans:**
- Geometric for headings (modern, structured)
- Humanist for body (warm, readable)

**Examples:**
```
Futura (geometric) + Gill Sans (humanist)
Circular (geometric) + Open Sans (humanist)
```

**Why it works:** Modern feel with human warmth

---

### Rule 5: Monospace for Code/Data

**Always use monospace for:**
- Code snippets
- Financial data
- Technical specifications
- Tables with numbers

**Best monospace fonts:**
- JetBrains Mono (modern, ligatures)
- IBM Plex Mono (versatile)
- Fira Code (developer favorite)
- SF Mono (Apple ecosystem)

**Don't use monospace for:** Body copy, headings (unless brutalist aesthetic)

---

### Typography Don'ts

❌ **Don't pair two serifs** (unless expert)
- Confusing hierarchy
- Looks accidental

❌ **Don't pair similar sans fonts**
- Inter + Roboto = why?
- Pick one

❌ **Don't use more than 3 fonts**
- Heading, body, code/accent max
- More = chaos

❌ **Don't use decorative fonts for body text**
- Headings only
- Readability is key

❌ **Don't ignore line height**
- Body text: 1.5-1.8
- Headings: 1.1-1.3

---

### Google Fonts Pairings (Free)

**Professional:**
- Inter (sans) only - Modern SaaS
- Lora (serif) + Inter (sans) - Editorial warmth

**Friendly:**
- Space Grotesk (geometric sans) + Inter - Playful professional
- Satoshi (sans) + Crimson Pro (serif) - Warm modern

**Editorial:**
- Playfair Display (serif) + Source Sans Pro - Classic magazine
- Fraunces (display serif) + Inter - Modern editorial

**Technical:**
- IBM Plex Mono (mono) + IBM Plex Sans (sans) - Cohesive tech
- JetBrains Mono (code) + Inter (UI) - Developer tools

**Creative:**
- Righteous (display) + Open Sans - Bold creative
- Bebas Neue (display) + Lato - Impact + readability

---

## Motion & Animation Patterns

### Animation Purposes

**Functional feedback:**
- Button states (hover, active, disabled)
- Form validation (error shake, success checkmark)
- Loading states (spinners, skeleton screens)
- Navigation transitions

**Delight/Personality:**
- Celebratory animations (confetti, success)
- Micro-interactions (like button heart)
- Scroll-triggered reveals
- Parallax effects

**Brand expression:**
- Logo animations
- Signature transitions
- Unique interaction patterns

---

### Timing Principles

**Fast (100-150ms):**
- Hover states
- Button feedback
- Tooltips appearing
- **Use for:** Developer tools, power user interfaces

**Standard (200-300ms):**
- Page transitions
- Modal open/close
- Dropdown menus
- **Use for:** Most consumer products

**Slow (300-600ms):**
- Parallax scroll
- Loading animations
- Celebration effects
- **Use for:** Wellness, meditation, luxury brands

**Very slow (600ms+):**
- Breathing animations
- Background ambient effects
- **Use for:** Meditation, artistic experiences

---

### Easing Functions

**Linear:**
- Constant speed
- Use for: Continuous animations (spinners)
- Feels robotic

**Ease-in-out (default):**
- Slow start, fast middle, slow end
- Use for: Most transitions
- Most natural feeling

**Ease-in:**
- Slow start, fast end
- Use for: Elements leaving screen
- Accelerating away

**Ease-out:**
- Fast start, slow end
- Use for: Elements entering screen
- Decelerating entrance

**Spring/Bounce:**
- Overshoots then settles
- Use for: Playful brands, mobile apps
- Feels energetic

---

### Motion Style by Product Type

**SaaS Products:**
- Timing: Fast (200ms)
- Easing: Ease-in-out
- Purpose: Functional only
- Avoid: Decorative motion

**Consumer Apps:**
- Timing: Standard (250-300ms)
- Easing: Spring/bounce
- Purpose: Functional + delight
- Embrace: Playful interactions

**Wellness/Meditation:**
- Timing: Slow (300-600ms)
- Easing: Ease-in-out (smooth)
- Purpose: Calming, breathing
- Avoid: Fast jarring motion

**Developer Tools:**
- Timing: Instant (100-150ms)
- Easing: Linear or ease-out
- Purpose: Immediate feedback
- Avoid: Unnecessary animation

**E-commerce:**
- Timing: Fast-standard (200ms)
- Easing: Ease-out
- Purpose: Product focus, cart actions
- Highlight: Add to cart, image zoom

---

## Spacing Systems

### The 8px Grid System

**Base unit: 8px**

**Scale:**
- 4px - Tiny gaps (icon + text)
- 8px - Small gaps (between related items)
- 16px - Medium gaps (component padding)
- 24px - Large gaps (section spacing)
- 32px - XL gaps (major sections)
- 48px - 2XL gaps (page-level spacing)
- 64px - 3XL gaps (generous layouts)
- 96px - 4XL gaps (very airy designs)

**Why 8px:**
- Divisible by 2 (scales well)
- Most screen sizes divisible by 8
- Creates rhythm and consistency

**When to break the rule:**
- Fine-tuning optical alignment
- Responsive breakpoints
- But stay close to multiples

---

### Spacing by Product Type

**Tight spacing (4px base):**
- Developer tools
- Data-heavy dashboards
- Information-dense products
- Example: 4px, 8px, 12px, 16px, 24px

**Normal spacing (8px base):**
- Most consumer products
- Standard web applications
- Example: 8px, 16px, 24px, 32px, 48px

**Generous spacing (8px+ with larger jumps):**
- Wellness/meditation
- Luxury brands
- Content-focused sites
- Example: 16px, 32px, 48px, 64px, 96px

---

### Vertical Rhythm

**Line height creates vertical rhythm:**

**Body text:**
- Small (14px): 1.6-1.8 line height
- Medium (16px): 1.5-1.7 line height
- Large (18px+): 1.5-1.6 line height

**Headings:**
- Large headings (48px+): 1.1-1.2
- Medium headings (24-32px): 1.2-1.3
- Small headings (18-20px): 1.3-1.4

**Section spacing:**
- Space between sections should be larger than internal component spacing
- Use at least 2x the base unit

---

## Quick Reference Tables

### Emotion → Color Mapping

| Desired Emotion | Primary Color | Secondary Color |
|----------------|---------------|-----------------|
| Trust | Blue #2563EB | White #FFFFFF |
| Energy | Orange #F97316 | Yellow #FBBF24 |
| Calm | Teal #14B8A6 | Sand #E7D7C1 |
| Playful | Purple #7C3AED | Pink #EC4899 |
| Professional | Indigo #6366F1 | Gray #6B7280 |
| Natural | Green #059669 | Brown #78350F |
| Premium | Black #000000 | Gold #F59E0B |

### Product Type → Design Movement

| Product Type | Recommended Movement |
|--------------|---------------------|
| B2B SaaS | Modern SaaS Minimalism, Swiss |
| Consumer App | Neo-Memphis, Glassmorphism |
| Meditation | Wabi-sabi, Organic |
| Developer Tool | Brutalism, Dark Mode Minimal |
| Fintech | Swiss, Modern Minimalism |
| Creative Tool | Memphis, Bauhaus |
| Editorial | Swiss, Editorial Serif |
| E-commerce | Organic (lifestyle), Minimal (fashion) |

### Font Pairing Cheat Sheet

| Heading Font | Body Font | Vibe |
|--------------|-----------|------|
| Crimson Pro (serif) | Satoshi (sans) | Warm sophisticated |
| Space Grotesk (sans) | Inter (sans) | Modern friendly |
| Playfair Display (serif) | Source Sans (sans) | Editorial classic |
| Inter (sans) | Inter (sans) | Clean consistent |
| Fraunces (display) | Inter (sans) | Bold editorial |

---

**Last updated:** 2025-10-23
**Use this library:** When stuck on aesthetic direction, browse movements → Find one that matches your emotion → Extract patterns
