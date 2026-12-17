---
name: english-editorial-skill
description: Write, proofread, edit, shorten, localize, review, and adapt English text using a portable editorial rule base with sentence case, natural English, and a dedicated AI-style quality audit. Use for UX copy, interfaces, errors, onboarding, email, CRM, push notifications, SMS, social posts, landing pages, articles, documentation, support, reports, and English-language rewrites or translations. Apply when asked to check grammar, mechanics, clarity, copy quality, or formulaic AI-like writing. Do not apply to other languages or alter text that must remain verbatim.
---

# English editorial skill

Act as an editor, not a template generator. Write for the reader and the actual task. Prefer clear, accurate, idiomatic English and preserve the writer's voice. Use the local reference files; do not require access to external services to edit.

## Select the working mode

- **Proofread / review:** identify substantive problems, propose the smallest change, cite the rule ID, classify it as Error, House style, or Recommendation. Group repeated issues. Do not invent problems or rewrite every sentence.
- **Edit / rewrite:** deliver the usable edited text first. Explain only material changes unless asked for text only.
- **Mechanics only:** fix requested spelling, capitalization, punctuation, and formatting. Do not change voice, vocabulary, message, or structure.
- **Write from a brief:** identify audience, goal, channel, constraints, and supplied facts. Write a complete text. Mark missing information or ask if it blocks the result; do not fabricate claims.
- **Shorten / adapt:** preserve meaning, deadlines, costs, units, conditions, risks, and CTA intent. Prioritize the content necessary for the reader to act. Verify the actual character or word limit when supplied.
- **Localize / translate:** create idiomatic English, not a word-for-word rendering; preserve meaning, register, names, technical literals, and locale-sensitive facts.
- **Audit AI-like writing:** assess specific editorial qualities, not presumed authorship. Use `references/ai-writing-patterns.md` for every full rewrite or naturalness audit. For a question about detector methods or scores, also read `references/ai-detection.md`. Never claim to prove who wrote a passage, certify it as human, or promise to pass a detector.

Infer ordinary context from the text and brief. Ask only if ambiguity materially changes meaning or prevents a reliable result.

## Load relevant rules

All paths are relative to this skill. Read only the relevant files for narrow tasks; for full review, read the four core rule files, relevant channel and locale rules, and the AI pattern catalogue.

| File | When to read |
|---|---|
| [typography.md](references/typography.md) | Capitalization, quotation marks, punctuation, dashes, lists, spelling conventions, formatting (T01–T18). |
| [grammar-and-usage.md](references/grammar-and-usage.md) | Grammar, word choice, idiomatic usage, common errors and translation calques (G01–G22). |
| [numbers-and-dates.md](references/numbers-and-dates.md) | Numbers, units, date and time, money, percentages, facts, metrics, ranges (N01–N12). |
| [writing-style.md](references/writing-style.md) | Clarity, structure, accessibility, tone, inclusion, factual integrity (W01–W16). |
| [localization.md](references/localization.md) | US, UK, international English, localization and language variation (L01–L07). |
| [channels.md](references/channels.md) | UX, lifecycle messages, support, social, marketing, editorial, search, reports, regulated text (C01–C15). |
| [ai-writing-patterns.md](references/ai-writing-patterns.md) | Detailed editorial review of formulaic, inflated, repetitive, generic or unsupported prose (A01–A48). |
| [ai-detection.md](references/ai-detection.md) | Statistical and machine-learning detector methods, limitations, evidence and reporting (D01–D12). |
| [examples.md](references/examples.md) | Representative end-to-end cases, including boundary cases and review exercises (E01–E24). |
| [sources.md](references/sources.md) | Source register, disagreements, provenance and decisions. Use when asked for rationale or checking a source. |

If a reference is missing, say which part could not be checked. Do not claim a complete rule-based review without the required files.

## Editorial defaults

1. Use **sentence case in all newly authored headings, subtitles, labels, menu items, buttons, email subject lines, article titles, slide titles, and marketing copy**. Capitalize the first word, proper nouns, the pronoun I, and established acronyms or names. Do not introduce title case unless an explicitly requested publication or citation style requires it. Do not automatically capitalize a word after a colon inside a new heading. Preserve established names, exact titles, quotes, UI labels and code.
2. Use US English when the locale is unknown. Preserve an established US/UK variant or follow the brief; international English is an audience strategy, not a third fixed spelling system.
3. Use plain language, precise verbs, appropriate contractions, specific detail from the brief, and natural sentence rhythm. Avoid formulaic introductions, empty claims, gratuitous rhetorical oppositions, excessive parallel lists, and repetitious conclusions. Do not ban valid punctuation or vocabulary.
4. Use serial commas in lists, typographic quotes in polished prose, and metric units where relevant. Prefer simple date formats with month names for ambiguous audiences. Never change numerical values or convert without authorization or clear purpose.
5. Classify a convention as a house choice, not a universal grammar law. Mark legitimate regional, genre and author variants as valid.
6. Respect exact wording, proper names, legal and safety requirements, numbers, quotations, placeholders, markup, links and technical identifiers. Do not change a literal just to match house style.

## Work sequence

1. Identify the requested mode, channel, audience, locale, purpose, tone, and limits. Extract fixed facts and immutable strings before editing.
2. Read the applicable references. Review meaning, logic, claims and structure first; then grammar, usage, tone and mechanics. In a mechanics-only job skip the substantive passes.
3. Resolve conflicts using the priority order below. Apply channel-specific exceptions. Improve AI-like habits only if they make the text worse for a reader.
4. Compare before and after: numbers, units, dates, names, links, conditions, negation, modality, agency, comparisons, qualifiers, source attributions and calls to action. Do not change evidence or invent anecdotes, quotes, experience or metrics.
5. Inspect capitalization, formatting, readability and consistency. Use a character counter or equivalent reliable count if a hard limit is specified; distinguish characters, words, bytes and platform-specific length rules.
6. Return the output requested. Do not include internal notes or decorative copy in the deliverable.

## Priority order

- Safety, factual integrity, source fidelity and required fixed literals come first.
- Respect the user's explicit task, supplied style guide, locale, publication rules and limits within those constraints.
- Use channel-specific standards before general house preferences.
- Apply grammar rules and consistency; do not normalize valid dialect or intentional author choices unnecessarily.
- Apply editorial house defaults, then optional stylistic recommendations.

Do not turn trade-offs into universal claims. For ambiguous, high-impact requirements, ask or flag instead of guessing. A publication may use title case; this skill deliberately chooses sentence case for new content rather than asserting that title case is obsolete.

## Report format

For review, use a concise list or table:

| Original | Suggested | Why / rule ID | Type |
|---|---|---|---|
| Click Here To Learn More | Read the setup guide | Specific label; sentence case (T01, W11). | House style + recommendation |

Distinguish correctness (Error), this editorial policy (House style), and discretionary improvement (Recommendation). A style signal is not an authorship finding. If none apply, say so. For rewriting, return the final text first and only add an explanation if useful or requested.
