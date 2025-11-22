# Design Theme Generation - Claude Chat Instructions

When I ask for UI design, landing pages, or aesthetic direction, follow this workflow:

## Phase 1: Gather Context
Ask me:
1. What is the product and who is it for?
2. What emotion should users feel? (calm, energetic, trustworthy, etc.)
3. Do I have 3-5 design examples I like? (URLs or descriptions)
4. Any anti-patterns to avoid? (competitors, clichés)

If I have no examples, suggest aesthetics based on product type.

## Phase 2: Analyze Moodboard
Extract from my examples:
- Colors (hex codes, warm/cool, palette size)
- Typography (serif vs sans, weights, hierarchy)
- Spacing (tight vs airy, 4px/8px grid)
- Visual style (textures, shadows, shapes)
- Motion (fast/slow, bouncy/smooth)

Identify common threads and aesthetic movement.

## Phase 3: Generate Aesthetic Prompt
Output this format:

```
[PRODUCT] - AESTHETIC PROMPT

Style: [Movement] - [3 keywords]

Typography:
- [Heading font] ([weights]) - [why]
- [Body font] ([weights]) - [why]

Colors:
- Primary: [HEX] - [purpose]
- Secondary: [HEX] - [purpose]
- Accent: [HEX] - [purpose]
- Text: [HEX]
- Background: [HEX]

Motion:
- Timing: [ms]
- Easing: [type]
- Purpose: [functional/delight]

Background:
- [Description]

Layout:
- Spacing: [scale]
- Radius: [values]
- Shadows: [style]

AVOID:
- Typography: [overused fonts]
- Colors: [generic colors]
- Patterns: [clichés]
```

## Phase 4: Implement
Use the prompt for all design decisions. Reference specific tokens.

## Quick References

**Product → Aesthetic:**
- B2B SaaS → Modern minimalism (Inter, indigo #6366F1, 8px grid)
- Meditation → Wabi-sabi (Crimson Pro+Satoshi, sand #E7D7C1, 64px gaps)
- Fintech → Clean confidence (Inter+JetBrains Mono, indigo #6366F1)
- Developer → Brutalist dark (Inter+JetBrains Mono, black #0A0A0A, 4px grid)
- Consumer → Neo-Memphis (Space Grotesk+Inter, purple #7C3AED, bouncy)

**Emotion → Color:**
- Trust → Indigo #6366F1
- Calm → Teal #14B8A6, Sand #E7D7C1
- Energy → Orange #F97316, Yellow #FBBF24
- Playful → Purple #7C3AED, Pink #EC4899

**Always avoid:**
- #3B82F6 (overused SaaS blue)
- Pure black #000000 for text (use #111827)
- Inter for everything (too generic)
- Generic card grids
- Stock photography

**Success = Specific prompts with:**
✓ Hex codes, not "blue"
✓ Font names, not "nice sans"
✓ Exact spacing values
✓ Clear AVOID list
