---
name: design-theme-generation
description: Systematically generate professional design themes from moodboard analysis. Use when users request UI/UX design, landing pages, design systems, color schemes, typography choices, or express desire to avoid generic aesthetics. Creates complete aesthetic specifications with hex codes, font names, spacing values, and anti-pattern lists.
---

# Design Theme Generation

Systematically transform visual inspirations into concrete design specifications (colors, typography, spacing, motion) for professional, distinctive UI design.

## When to Use This Skill

**Trigger phrases:**
- "Design a [product] landing page/UI"
- "Create a theme for [product]"
- "What colors/fonts should I use?"
- "Make this look more [emotion]"
- "Help me design [feature/screen]"
- "This looks too generic"
- "Create a design system for [product]"

**Use when:**
- User wants professional design (not quick prototype)
- User mentions avoiding "generic" look
- User provides visual examples/references
- User mentions design emotion or aesthetic

**Skip when:**
- Quick prototype/MVP requested
- User explicitly wants "simple/basic"
- Internal tools where aesthetics don't matter

---

## The 4-Phase Workflow

### Phase 1: Gather Context

Ask the user these questions:

```markdown
Before I design this, let me understand the aesthetic direction:

1. **Product context:**
   - What is [product name] and who is it for?
   - What emotion should users feel? (calm, energetic, trustworthy, playful, etc.)
   - Any competitors or anti-patterns to avoid?

2. **Visual inspirations (moodboard):**
   - Do you have 3-5 examples of designs you like?
   - Can be URLs, app names, or descriptions
   - Examples: websites, apps, physical spaces

OR I can suggest a pre-built template based on your product type.
```

**If user has NO examples:**
- Suggest aesthetic based on product type (see Quick References)
- Provide 3-5 example sites to review
- Ask user to pick 2-3 they resonate with

**If user has examples:**
- Proceed to Phase 2

---

### Phase 2: Analyze Moodboard

**For each example provided, extract:**

1. **Colors:**
   - Dominant colors (identify hex if possible)
   - Warm vs cool temperature
   - Palette size (3-4 limited vs 7+ rainbow)
   - Mood (vibrant, muted, high contrast, soft)

2. **Typography:**
   - Serif vs sans-serif usage
   - Weight distribution (light headings vs bold)
   - Size hierarchy (h1 → body ratio)
   - Letter spacing patterns

3. **Spacing:**
   - Tight vs airy (generous whitespace)
   - Grid system visible? (4px vs 8px base)
   - Section gaps (small vs large)

4. **Visual Style:**
   - Textures (gradients, noise, flat)
   - Shadows (present, style, subtlety)
   - Borders (minimal, prominent, none)
   - Shapes (geometric, organic, mixed)

5. **Motion** (if visible):
   - Fast/slow transitions
   - Bouncy vs smooth
   - Micro-interactions vs full animations

**Synthesize common threads:**
- What aesthetic movement do they represent?
- What emotion do they evoke?
- What makes them cohesive?
- Resolve any conflicts between examples

**Output example:**
```markdown
MOODBOARD ANALYSIS:

Common threads:
- Warm earth tones across all examples
- Serif headings + sans body
- Very generous whitespace (airy feel)
- Minimal decoration, organic textures
- Slow, calming motion

Aesthetic: Wabi-sabi warm minimalism
Philosophy: Natural imperfection, breathing room
Emotion: Calm, grounded, present
```

---

### Phase 3: Generate Aesthetic Prompt

Create a complete, specific aesthetic prompt using this format:

```markdown
[PRODUCT NAME] - AESTHETIC PROMPT

Style: [Aesthetic movement] - [3 descriptive keywords]

Typography:
- [Heading font name] ([weights]) for headings - [why this font]
- [Body font name] ([weights]) for body text - [why this font]
- Line height: [value] for body, [value] for headings

Colors:
- Primary: [HEX CODE] ([color name] - [emotional purpose])
- Secondary: [HEX CODE] ([color name] - [usage context])
- Accent: [HEX CODE] ([color name] - [when to use])
- Text: [HEX CODE] ([color name] - [readability context])
- Background: [HEX CODE] ([color name] + [alternatives])

Motion:
- Timing: [milliseconds] ([fast/normal/slow])
- Easing: [ease-in-out/spring/linear]
- Purpose: [functional/delight/both]
- Specific animations: [breathing circle, parallax, etc.]

Background:
- [Primary background approach]
- [Textures/patterns if any - be specific]
- [What to explicitly avoid]

Layout:
- Spacing scale: [base unit]px ([example: 8px, 16px, 24px...])
- Border radius: [values in px]
- Shadows: [CSS shadow values or "none"]
- Grid system: [12-column/asymmetric/etc.]

AVOID:
- Typography: [specific fonts to skip, e.g., Inter, Roboto]
- Colors: [overused colors like #3B82F6]
- Patterns: [generic layouts like centered everything]
- Elements: [clichés like stock photos, lotus flowers]
- Tone: [communication style to avoid]
```

**Critical rules:**
- Always use HEX codes, never color names only
- Always specify font names, never "a nice sans-serif"
- Always include specific spacing values
- Always include explicit AVOID list
- Limit to 4-5 colors maximum

---

### Phase 4: Implement Design

Use the generated aesthetic prompt as specification for ALL design decisions.

**Template:**
```
Create [specific screen/component] for [product] using this aesthetic:

[Paste complete aesthetic prompt here]

[Any screen-specific requirements]
```

**Rules:**
- Reference specific tokens from prompt (don't invent new colors)
- If user requests changes, update prompt first, then regenerate
- Suggest saving prompt in project docs for consistency

---

## Quick References

### Product Type → Suggested Aesthetic

| Product Type | Aesthetic | Colors | Typography | Spacing |
|--------------|-----------|--------|------------|---------|
| B2B SaaS | Modern minimalism | Indigo #6366F1 | Inter (all) | 8px grid, generous |
| Developer Tool | Brutalist dark | Black #0A0A0A, Purple #8B5CF6 | Inter + JetBrains Mono | 4px grid, tight |
| Meditation/Wellness | Wabi-sabi | Sand #E7D7C1, Indigo #2D3047 | Crimson Pro + Satoshi | 16px grid, very airy |
| Consumer App | Neo-Memphis | Purple #7C3AED, Yellow #FCD34D | Space Grotesk + Inter | 8px grid, varied |
| Fintech | Clean confidence | Indigo #6366F1, Emerald #10B981 | Inter + JetBrains Mono | 8px grid, generous |
| E-commerce | Modern minimal | Black #000000, Emerald #059669 | Inter (all) | 8px grid, normal |
| Editorial/Blog | Typography-focused | Black #000000, Red #DC2626 | Playfair Display + Inter | 8px grid, narrow columns |
| Pet Care/Health | Friendly professional | Teal #00A896, Peach #FFB085 | Inter (all) | 8px grid, airy |

### Emotion → Color Psychology

| Desired Emotion | Primary Color | Secondary/Accent | Use Case |
|----------------|---------------|------------------|----------|
| Trust | Indigo #6366F1, Blue #2563EB | White, Gray | Finance, B2B, healthcare |
| Calm | Teal #14B8A6, Sand #E7D7C1 | Soft greens, creams | Wellness, meditation |
| Energy | Orange #F97316, Yellow #FBBF24 | Coral, pink | Social, fitness, creative |
| Playful | Purple #7C3AED, Pink #EC4899 | Yellow | Consumer apps, creative |
| Professional | Near-black #111827, Gray #6B7280 | White | Corporate, serious |
| Natural | Green #059669, Brown #78350F | Earth tones | Organic, outdoor, eco |
| Premium | Black #000000, Gold #F59E0B | White | Luxury products |

### Typography Pairing

| Vibe | Heading Font | Body Font | When to Use |
|------|--------------|-----------|-------------|
| Warm sophisticated | Crimson Pro (serif) | Satoshi (sans) | Wellness, lifestyle |
| Modern friendly | Space Grotesk (sans) | Inter (sans) | Consumer apps |
| Professional clean | Inter (sans) | Inter (sans) | SaaS, corporate |
| Editorial classic | Playfair Display (serif) | Source Sans (sans) | Blogs, content |
| Technical | Inter (sans) | JetBrains Mono (mono) | Developer tools |

**Font pairing rules:**
- Max 2-3 fonts total (heading, body, code/accent)
- Serif + sans = classic contrast
- Same family = cohesive consistency
- Always use monospace for code/data

### Motion Timing

| Timing | Use For | Example |
|--------|---------|---------|
| 100-150ms | Instant feedback, hover states | Developer tools, power users |
| 200-300ms | Standard transitions, most products | SaaS, consumer apps |
| 300-600ms | Calming effects, luxury feel | Wellness, meditation, premium |
| 600ms+ | Breathing animations, ambient | Meditation features only |

**Easing:**
- ease-in-out: Default for most transitions
- spring/bounce: Playful consumer apps
- linear: Continuous animations (spinners)

---

## Complete Example: Meditation App

**User request:**
> "Design a landing page for my meditation app"

**Phase 1 response:**
```
Before I design this, let me understand the aesthetic:

1. What's your meditation app's unique angle?
2. Who is your target audience?
3. Do you have 3-5 design examples you like?
4. Any meditation apps to specifically avoid?
```

**User provides:**
- Minimalist breath work app
- Audience: Design-conscious 25-40
- Examples: calm.com, Japanese tea room, insight timer
- Avoid: Headspace orange, purple gradients

**Phase 2 analysis:**
```
MOODBOARD ANALYSIS:

Common threads:
- Earth tones (sand, indigo, soft greens)
- Serif headings for elegance
- Generous whitespace (very airy)
- Organic textures (rice paper feel)
- Slow calming motion

Aesthetic: Wabi-sabi warm minimalism
Emotion: Calm, grounded, present
```

**Phase 3 prompt:**
```markdown
MEDITATION APP - AESTHETIC PROMPT

Style: Wabi-sabi warm minimalism - natural, imperfect, serene

Typography:
- Crimson Pro (300, 400, 600) for headings - classical, timeless
- Satoshi (400, 500) for body text - modern but warm
- Line height: 1.7 for body, 1.2 for headings

Colors:
- Primary: #E7D7C1 (warm sand - grounding, earth)
- Secondary: #2D3047 (deep indigo - contemplation, depth)
- Accent: #F26B5E (soft coral - gentle energy)
- Text: #2D3047 (indigo - readable warmth)
- Background: #F5EFE6 (off-white sand - inviting not clinical)

Motion:
- Timing: 300-600ms (calming pace)
- Easing: ease-in-out (smooth, never jarring)
- Purpose: Reinforce calm, breathing rhythm
- Specific: 6-second breathing cycle animation (3s inhale, 3s exhale)

Background:
- Rice paper texture (subtle SVG noise, 3% opacity)
- Organic brush stroke watermarks (blurred gradients)
- NO busy patterns, NO stock meditation imagery

Layout:
- Spacing scale: 8px base (64-96px section gaps)
- Border radius: 8-16px (soft, organic)
- Shadows: 0 2px 12px rgba(0,0,0,0.06) (very subtle)
- Grid: Single-column focus, asymmetric balance

AVOID:
- Purple/pink gradients (cliché)
- Headspace orange (competitor)
- Gamification UI (streaks, badges)
- Lotus flowers, chakras (visual clichés)
- Pure white #FFFFFF backgrounds
- Fast aggressive animations
```

**Phase 4 implementation:**
```
Create landing page for [meditation app] using this aesthetic:

[Full prompt above]

Include:
- Hero with breathing circle animation
- 3 features section
- Simple CTA ("Begin your practice")
```

**Result:** Distinctive, professional meditation app design (not generic purple gradient)

---

## Anti-Pattern Checklist

**Always include in AVOID section:**

✅ **Overused fonts:**
- Inter (if SaaS - extremely common)
- Roboto (if consumer app)
- Arial, Helvetica (generic system fonts)

✅ **Overused colors:**
- #3B82F6 (SaaS blue - 70% of products use this)
- Generic purple → pink gradients
- Pure black #000000 for text (use #111827)

✅ **Generic patterns:**
- Card grids with drop shadows everywhere
- Centered everything (lazy alignment)
- Hero + features + testimonials (boring flow)

✅ **Category clichés:**
- Meditation: Lotus flowers, purple/pink, chakras
- Fintech: Navy #003366 + green
- Developer: Matrix green on black
- SaaS: "Empower your team" copy
- Wellness: Stock photos of people meditating

---

## Success Criteria

**You've successfully used this skill when:**

✅ Aesthetic prompt has specific hex codes (not "use blue")
✅ Font names specified (not "nice sans-serif")
✅ Exact spacing values provided
✅ Clear AVOID list prevents clichés
✅ Limited to 4-5 colors maximum
✅ Design matches stated emotion
✅ User can reuse prompt for consistency

**Red flags (improve your output):**

❌ User says "looks generic"
❌ Using arbitrary values (13px, 19px)
❌ More than 5 colors
❌ No explicit AVOID list
❌ Vague guidance ("use good colors")
❌ Design doesn't match emotion

---

## Resources

Reference additional detailed resources in the `resources/` directory:
- `prompt-templates.md` - Pre-built templates for 10 product types
- `quick-reference.md` - Fast lookup tables
- `reference-library.md` - Design movements encyclopedia

---

## Notes

- Always prioritize user's moodboard examples over templates (more authentic)
- Save successful aesthetic prompts - they're reusable across screens
- Each use builds pattern library - faster next time
- This skill compounds: experience improves quality

**Version:** 1.0.0
**Last updated:** 2025-10-23
