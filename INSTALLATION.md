# Claude Skill Installation Guide

## Design Theme Generation Skill

---

## What You're Installing

A Claude Skill that automatically helps you generate professional design themes from moodboard analysis.

**Auto-triggers when you ask Claude about:**
- UI/UX design
- Landing pages
- Color schemes
- Typography choices
- "This looks too generic"
- Design systems

---

## Installation Steps

### Step 1: Locate the ZIP File

The skill is packaged as:
```
/Users/sumant/.claude/context/design-theme-system/design-theme-generation.zip
```

**To open the folder:**
```bash
open ~/.claude/context/design-theme-system
```

You'll see the file `design-theme-generation.zip` ready to upload.

---

### Step 2: Upload to Claude.ai

1. **Go to claude.ai**

2. **Open Settings**
   - Click your profile icon (bottom left)
   - Select "Settings"

3. **Navigate to Skills**
   - Find "Skills" in the left sidebar
   - Make sure Skills are **enabled** (toggle should be ON)

4. **Upload the Skill**
   - Click "+ Upload Skill" or similar button
   - Select `design-theme-generation.zip` from your Downloads or the folder above
   - Wait for upload to complete

5. **Verify Installation**
   - You should see "Design Theme Generation" in your Skills list
   - Description: "Generate professional design themes from moodboard analysis..."

---

### Step 3: Test the Skill

**In a new Claude chat, try:**

```
Design a landing page for my meditation app
```

**You should see Claude automatically:**
1. Ask for product context (emotion, audience, anti-patterns)
2. Request moodboard examples (3-5 visual inspirations)
3. Analyze patterns from your examples
4. Generate complete aesthetic prompt with hex codes, fonts, spacing
5. Be ready to implement the design

**Other test prompts:**
```
What colors should I use for a fintech app?

Create a design theme for my language learning app

Help me design a landing page that doesn't look generic
```

---

## How It Works

### Auto-Invocation

The skill automatically activates when Claude detects design-related requests based on the description field:

> "Generate professional design themes from moodboard analysis. Use when user requests UI/UX design, landing pages, color schemes, typography, or wants non-generic aesthetics."

**Trigger phrases:**
- "Design a [product] landing page"
- "Create a theme for [product]"
- "What colors/fonts should I use?"
- "This looks too generic"

### The Workflow

Once activated, Claude follows a 4-phase systematic process:

```
Phase 1: Gather Context
└─ Asks about product, emotion, audience, anti-patterns

Phase 2: Analyze Moodboard
└─ Extracts colors, typography, spacing, style from your examples

Phase 3: Generate Aesthetic Prompt
└─ Creates complete specification with hex codes, fonts, spacing, AVOID list

Phase 4: Implement Design
└─ Uses the prompt to create your actual design
```

---

## What's Included

### Main Skill File (SKILL.md)
- Complete 4-phase workflow
- Quick reference tables
- Complete example (meditation app)
- Success criteria checklist

### Resource Files

**prompt-templates.md** - 8 pre-built templates:
- Modern SaaS
- Developer Tool
- Meditation/Wellness
- Playful Consumer
- Fintech
- E-commerce
- Pet Care
- Editorial

**quick-reference.md** - Fast lookups:
- Product type → Aesthetic mapping
- Emotion → Color psychology
- Typography pairing guide
- Spacing/motion reference

**reference-library.md** - Deep knowledge:
- 10 design movements explained
- Color psychology
- Typography detailed rules
- Anti-pattern checklist

---

## Usage Examples

### Example 1: Simple Request

**You:**
> "Design a landing page for my SaaS product"

**Claude (using skill):**
```
Before I design this, let me understand the aesthetic direction:

1. What does your SaaS product do and who is it for?
2. What emotion should users feel when they visit?
3. Do you have 3-5 design examples you like? (URLs or descriptions)
4. Any SaaS sites to specifically NOT look like?

OR I can suggest starting with a "Modern SaaS Minimalism"
template. Would you like to see that first?
```

---

### Example 2: With Moodboard

**You:**
> "Create a theme for my meditation app. I like calm.com, the Japanese
> tea room aesthetic, and Insight Timer. Avoid Headspace's orange and
> purple gradients."

**Claude:**
```
MOODBOARD ANALYSIS:

Common threads:
- Earth tones (sand, indigo, soft greens)
- Serif headings for elegance
- Very generous whitespace
- Organic textures (rice paper feel)
- Slow, calming motion

Aesthetic: Wabi-sabi warm minimalism

[Then generates complete aesthetic prompt with:]
- Colors: Warm sand #E7D7C1, Deep indigo #2D3047, Soft coral #F26B5E
- Typography: Crimson Pro + Satoshi
- Motion: 6-second breathing cycles
- Layout: 64-96px gaps, soft 8-16px radius
- AVOID list: Purple gradients, lotus flowers, etc.

Ready to implement the landing page using this aesthetic?
```

---

## Troubleshooting

### Skill Not Activating

**Issue:** Claude isn't using the skill for design requests

**Solutions:**
1. Check that Skills are enabled in Settings
2. Verify "Design Theme Generation" appears in your Skills list
3. Try more explicit trigger phrases: "Use the Design Theme Generation skill to..."
4. Start a new chat (skills may not activate mid-conversation)

### Upload Failed

**Issue:** ZIP file won't upload

**Solutions:**
1. Check file size (should be ~50-100KB)
2. Verify the ZIP contains `SKILL.md` at the root
3. Try re-downloading from the original location
4. Contact Claude support if persistent

### Wrong Aesthetic Generated

**Issue:** Design doesn't match what you wanted

**Solutions:**
1. Provide more specific moodboard examples (3-5 is optimal)
2. Be explicit about anti-patterns to avoid
3. Describe the desired emotion in detail
4. Reference the Quick Reference tables for guidance

---

## Updating the Skill

If you make changes to the source files:

```bash
# Navigate to the directory
cd ~/.claude/context/design-theme-system

# Recreate the ZIP
zip -r design-theme-generation.zip design-theme-generation/

# Re-upload to claude.ai (will replace existing)
```

---

## Where to Find Everything

**ZIP file location:**
```
~/.claude/context/design-theme-system/design-theme-generation.zip
```

**Source files (for editing):**
```
~/.claude/context/design-theme-system/design-theme-generation/
├── SKILL.md (main skill)
└── resources/
    ├── prompt-templates.md
    ├── quick-reference.md
    └── reference-library.md
```

**Full documentation system:**
```
~/.claude/context/design-theme-system/
├── README.md (complete overview)
├── framework.md (deep dive on methodology)
├── moodboard-guide.md (how to analyze examples)
├── theme-examples.md (5 complete worked examples)
└── tools/moodboard-analyzer.html (interactive tool)
```

---

## Tips for Best Results

### Curating Moodboards

✅ **DO:**
- Provide 3-7 examples (not more)
- Mix real products + aspirational concepts
- Choose cohesive style (shared visual DNA)
- Include context (product type, emotion)

❌ **DON'T:**
- Mix conflicting aesthetics (brutalism + wabi-sabi)
- Provide only competitor sites
- Use only Dribbble concepts (add real products)

### Working with Claude

- Be specific about constraints ("Mobile-first", "Dark mode")
- Mention competitors to avoid
- Iterate on specific tokens ("Can we make the yellow warmer?")
- Save successful prompts for reuse

---

## Support & Feedback

**Questions?**
- Check the full documentation in `~/.claude/context/design-theme-system/`
- Review worked examples in `theme-examples.md`
- Use the interactive tool at `tools/moodboard-analyzer.html`

**Skill Not Working?**
- Verify installation in claude.ai Settings → Skills
- Try starting a new chat
- Use explicit trigger: "Use Design Theme Generation skill to..."

**Want to Improve the Skill?**
- Edit source files in `design-theme-generation/`
- Recreate ZIP file
- Re-upload to claude.ai

---

## Next Steps After Installation

1. **Test with a simple request:**
   ```
   "Design a landing page for [your product]"
   ```

2. **Try with a moodboard:**
   - Gather 3-5 design examples you like
   - Share URLs or descriptions with Claude
   - Get a complete aesthetic prompt

3. **Use a pre-built template:**
   ```
   "Use the Modern SaaS template to design..."
   ```

4. **Save successful prompts:**
   - Copy the generated aesthetic prompt
   - Paste into your project README or design docs
   - Use for consistency across all screens

---

## Version Information

**Skill Version:** 1.0.0
**Created:** 2025-10-23
**Compatibility:** Claude.ai Pro/Team/Enterprise with Skills enabled

---

**You're all set!** The Design Theme Generation skill is ready to use in claude.ai.
