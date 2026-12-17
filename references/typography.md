# Typography and mechanics

**Scope:** new English prose and user-facing copy. Error = correctness or changed meaning; House = this style policy; Recommendation = improve when adapted to the channel. Use [sources.md](sources.md) for background (S01–S11).

## T01 — Sentence case, everywhere by default (House)

Capitalize the first word of a newly authored heading, subtitle, label, button, menu, subject line, article title, slide title, CTA and standalone phrase. Lowercase ordinary words. Retain proper names, I, days, months, languages, nationalities and initialisms (API, US, AI). In a single heading, use lowercase after a colon except when the next word needs a capital independently; separate full sentences begin with a capital. Preserve deliberate brand spelling, code and the exact published title in a quote or citation. Do not run a blind lowercase transform.

| Avoid by default | Use |
|---|---|
| How To Set Up Your Account | How to set up your account |
| Manage Your API Keys | Manage your API keys |
| What We Learned About AI In March | What we learned about AI in March |
| Getting Started: What You Need | Getting started: what you need |
| Start Free Trial | Start free trial |
| How I learned to use iOS | How I learned to use iOS |

Title case (capitalizing major words, not literally each word or letter) is valid in many publishing and bibliographic styles, book titles, brand names, events and some media headlines. It is **not** this skill's default, even for a new newspaper-style headline, unless required by a supplied guide. ALL CAPS is a separate convention. S01 and S02 support sentence case; capitalization after a colon is a deliberate house variant, not an attributed universal rule.

## T02 — Proper names and internal capitalization (Error/House)

Use ordinary case for roles, generic teams and features unless an official name demands otherwise.
- Avoid: Our Customer Support Team will contact you.
- Prefer: Our customer support team will contact you.
- Preserve: Microsoft Azure, OpenAI, iPhone, YouTube, McDonald’s, JavaScript, US, PDF, 401(k), existing quoted UI label `Account Settings`.
- In prose: “a chief marketing officer”; before a name follow the required title convention. Don't invent capitalization to imply official branding.

## T03 — End punctuation (Error/House)

Use periods in full prose sentences; question marks for real direct questions. Avoid periods after standalone short labels, headings and button text. If an interface description contains complete sentences, punctuate normally. Use exclamation marks sparingly and contextually.
- Avoid: Save changes. (button)
- Use: Save changes
- Use: We couldn't save your changes. Try again. (error message)
- Preserve punctuation inside literal values and quoted text.

## T04 — Commas (Error/House)

Separate introductory clauses where needed, nonessential phrases, coordinate items and independent clauses joined by a coordinating conjunction. Do not put a comma between subject and verb, or verb and its object. Use the serial/Oxford comma in lists of three or more by default; rewrite if punctuation cannot resolve ambiguity. AP or a supplied UK house style may differ.
- Avoid: Your account, is ready.
- Use: Your account is ready.
- Use: We tested the web app, the mobile app, and the API.
- Use: When the export is ready, we’ll email you.

## T05 — Lists and parallelism (House/Recommendation)

Use numbered lists for ordered steps or ranking; bullets for unordered options. Begin list items consistently (e.g., all verbs). Full sentences use terminal punctuation; short fragments normally do not. Do not add a colon mechanically to a fragment that grammatically continues into the list. Avoid a list merely to make a one-sentence thought look substantive.
- Use steps: 1. Open your settings. 2. Select Security. 3. Change your password.
- Use options: email alerts; SMS alerts; push notifications.

## T06 — Quotation marks (House)

In polished US prose use curly double quotes (“...”) and single quotes (‘...’) for a nested quotation. Straight quotes are valid and preferred in plain-text code, command examples, data, and some documentation style guides. In US prose, sentence-level periods and commas generally belong inside closing quotes; question marks and exclamation marks depend on what they apply to. For exact technical strings, avoid inserting any punctuation into the string (or use inline code). In UK prose follow the brief's quotation convention; punctuation placement is typically more logical/contextual.
- US: She called it “a useful shortcut.”
- Technical: Enter `ready` and press Enter.
- Preserve an exact quote and distinguish added editorial notation.

## T07 — Apostrophes and contractions (Error/House)

Mark possession and omitted letters, not ordinary plurals. Distinguish its (possessive) / it's (it is or it has), your / you're, whose / who's. Singular noun: the editor’s notes; regular plural: the editors’ notes; irregular plural: children’s books. Decades and acronyms normally take no apostrophe for plural: 1990s, URLs. For singular proper names ending in s, use ’s unless a named style specifies otherwise.
- Avoid: Two PDF's are ready.
- Use: Two PDFs are ready.
- Use: It’s updating its settings.
- Do not change ASCII apostrophes in source code, tokens or URLs.

## T08 — Hyphens (Error/House)

Join compound modifiers when needed before a noun: a 30-day trial, part-time role, up-to-date instructions. Often omit hyphens after the noun if idiomatic: the instructions are up to date. Do not hyphenate an obvious -ly adverb + adjective: a fully automated task. Consult the dictionary for lexical compounds and follow supplied spellings. Preserve fixed keys, identifiers, negative signs and phone numbers.
- Avoid: a 30 day trial
- Use: a 30-day trial
- Use: a trial that lasts 30 days.

## T09 — Em dash, en dash, and hyphen (House/Recommendation)

An em dash (—) can mark a real interruption or parenthesis. US house style uses no spaces around it; UK house styles vary and may use a spaced en dash (–). Use a comma, parentheses or a period when they convey the same relationship more clearly. Avoid serial decorative dashes and forced contrasts, not the legitimate mark itself. For compact ranges choose an en dash (e.g., 5–8 pages); for prose prefer “5 to 8 pages” when clearer. Technical guides may require ASCII hyphens. A true minus sign (−) is useful in polished math, while code uses ASCII -.
- Use: The update is optional—you can skip it.
- Use: The update is optional. You can skip it.
- Avoid: from 5–8 pages; use from 5 to 8 pages.

## T10 — Colons and semicolons (Error/House)

Use a colon after a complete lead-in to introduce an explanation, list, or example; use a colon in labels if the format calls for it. A semicolon can link independent clauses or separate complex list items. In a heading use T01. Do not use semicolons simply to avoid writing a full stop.
- Avoid: The file includes: dates and prices. (prose)
- Use: The file includes dates and prices.
- Use: Two values are required: the start date and the price.
- Use: The upload succeeded; the preview is still processing.

## T11 — Ellipses and repeated punctuation (House)

Use an ellipsis (…) or three dots according to platform convention for intentional omission, trailing thought, or ongoing activity. Don't use it to create artificial suspense in ordinary copy. Use one punctuation mark unless an intentionally expressive social voice requires more. Preserve source quotation omission conventions.
- Avoid: Something BIG is coming!!!...
- Use: Registration opens tomorrow. (if supplied)
- Use status: Uploading… (if actively uploading)

## T12 — Spaces and nonbreaking groups (House)

Use one space after sentence punctuation and no spaces before commas, periods, question marks, etc. In designed text, keep values with units and inseparable names where possible using nonbreaking spaces; avoid invisible transformations in code, CSV, forms or length-limited channels. Remove repeated accidental spaces.

## T13 — Abbreviations, initialisms and acronyms (House)

Spell out unfamiliar abbreviations at first use when space and audience warrant, giving the short form in parentheses only if reused. Common ones may stand alone (USB, PDF). Prefer plain words to obscure abbreviations in interfaces. Use lowercase for expanded common terms and plural s without an apostrophe.
- Use: conversion rate (CR), then CR.
- Use: an FAQ, a URL (article based on sound).
- Don't expand official labels incorrectly or invent a definition.

## T14 — Slashes, ampersands, and symbols (House)

Use “and” / “or” when relationship matters. Avoid ambiguous and/or unless exact legal/technical meaning must remain; clarify alternatives. Use ampersands in official names, compact labels or brand patterns only. Preserve path separators, fractions and operators.
- Avoid: Create/Update your profile. (unclear)
- Use: Create or update your profile.
- Preserve: R&D, AT&T, /api/v1, input/output when established.

## T15 — Emphasis, links and rich text (House/Recommendation)

Use emphasis selectively and semantically; don't use ALL CAPS, stacked bold/italic, or scare quotes to imply importance. Use meaningful links (e.g., “Read the refund policy”) instead of “click here.” Keep link destination exact. Preserve code in code formatting and use semantic heading levels; visual weight is not a substitute for structure.

## T16 — Emoji, icons and expressive formatting (Recommendation)

Use emoji only when suitable for audience, accessible alongside text, and useful to tone. Do not encode important state solely in color or emoji. Avoid emoji on every bullet, multiple decorative symbols, or playful reactions to high-stakes failure. Honor platform and brand conventions; never strip intentional emoji from a mechanics-only edit.

## T17 — Words as words, labels, and exact identifiers (House)

When referencing a real UI element, reproduce its label exactly, even when it uses another capitalization style. Use bold or quotation marks where needed for UI text; use code formatting for literals, commands, paths, filenames and variables. In technical work, prefer straight quotes and ASCII where required.
- Use: Select **Account Settings**. (actual UI label)
- Preserve: `{first_name}`, `user_id`, `README.md`, `https://example.com?a=1`.

## T18 — Spelling, prefixes and special typography (House/Recommendation)

Choose one locale dictionary and use it consistently. Follow established compounds (email, website, online, log in as a verb, login as a noun/adjective); retain market-specific wording when required. Don't silently modernize historic or quoted spelling. Use italics for work titles when the publication requires them, and preserve original official capitalization in references.
