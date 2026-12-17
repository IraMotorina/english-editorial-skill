# English editorial skill — write, edit and review English text with AI

A portable editorial skill for AI assistants. It helps writers, editors, designers, product managers and founders create and improve clear, accurate, natural English: from a single button to a launch announcement, a help article or a long-form text.

**Created by [Ira Motorina](https://motorina.work/)**, author of a [Telegram channel](https://t.me/irina_motorina_work) for editors and designers learning to use AI and work faster.

Companion project: [Editorial Skill for Russian](https://github.com/IraMotorina/editorial-skill).

**License:** [CC0 1.0 Universal](LICENSE). Original materials in this package are dedicated to the public domain to the extent permitted by law. You may copy, adapt, and use them, including commercially, without mandatory attribution. Attribution is appreciated, not required. Third-party sources, names, and trademarks remain subject to their own rights. [Official CC0 deed](https://creativecommons.org/publicdomain/zero/1.0/).

The core editorial choice is **sentence case**, not title case. The default is US English with support for UK and international audiences. The skill distinguishes grammar rules from house style and suggestions. It includes an extensive catalogue of formulaic AI-like writing and a separate, sourced guide to how detection systems actually work and where they fail.

## What's inside

- [SKILL.md](SKILL.md) — operating instructions, review modes, priorities and output.
- [Typography and mechanics](references/typography.md) — capitalization, punctuation, spacing and formatting.
- [Grammar and usage](references/grammar-and-usage.md) — grammar, vocabulary, idiomatic English and common calques.
- [Numbers and dates](references/numbers-and-dates.md) — dates, amounts, units, comparisons and preservation of facts.
- [Writing style](references/writing-style.md) — plain English, structure, tone, accessibility and inclusivity.
- [Localization](references/localization.md) — US, UK and international English.
- [Channels](references/channels.md) — interface, CRM, email, articles, social, marketing and other formats.
- [AI writing patterns](references/ai-writing-patterns.md) — specific editorial symptoms, examples, fixes and exceptions.
- [AI detection](references/ai-detection.md) — documented method families, limitations, and responsible interpretation.
- [Examples](references/examples.md) — 24 integrated cases and expected behavior.
- [Sources](references/sources.md) — public style guides, research and editorial decisions.

## How to use it

1. Download the entire folder or ZIP and unzip it. Keep `SKILL.md` and `references/` together.
2. Import the folder into an AI tool that supports Agent Skills; the specific import method depends on the tool. If it only accepts a ZIP, use an archive with the skill folder intact. If the tool does not support skills, add the main instruction and the relevant reference files to a project or conversation and ask it to apply them.
3. Give the assistant a draft or brief, the channel and audience, and any hard constraints or required style guide.

No external services or API keys are needed to apply the local editorial rules. Checking new facts may require reliable external sources. Never put private client or employee material in a public repository.

## Example prompts

- “Proofread this English email using english-editorial-skill. List only issues and classify them.”
- “Rewrite this onboarding screen in sentence case. Keep the exact product name and character limits.”
- “Make this LinkedIn post sound less formulaic. Keep my viewpoint, facts and tone.”
- “Adapt this help article for UK English without changing any deadlines or prices.”
- “Audit the AI-like patterns in this draft, but don't guess who wrote it.”
- “Write a push notification from this brief, no more than 80 characters.”

## Maintenance

Keep stable rule IDs, extend original examples, and check new rules against the integrated cases. The style defaults are editorial decisions, not a claim that competing guides are incorrect. For detector methods, check the latest vendor documentation before repeating version-specific claims.

This repository-ready package is version 1.0, prepared on 17 December 2026. Examples are synthetic. It does not identify AI authorship, contain a detector, or promise to defeat a detector.
