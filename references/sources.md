# Sources and editorial decisions

The rule base synthesizes public guidance and research; its examples, rule groupings, and editorial policies are original. It is not a reproduction of a third-party manual. Source review date: 17 December 2026. Use this register for rationale; verify current versions before making new factual claims about specific products or research.

## Editorial standards

| ID | Source | Supports / limits |
|---|---|---|
| S01 | Microsoft Writing Style Guide, [Capitalization](https://learn.microsoft.com/style-guide/capitalization) and [Top 10 tips](https://learn.microsoft.com/style-guide/top-10-tips-style-voice) | Sentence-style capitalization, proper names, serial commas, mechanics, concise language. Microsoft capitalizes the first word after some heading colons; this skill chooses lowercase unless independently required. |
| S02 | Google Developer Documentation Style Guide, [Headings and titles](https://developers.google.com/style/headings) and [Highlights](https://developers.google.com/style/highlights) | Sentence case and descriptive headings, content hierarchy, task-based directions; technical documentation context. |
| S03 | Microsoft, [Grammar and parts of speech checklist](https://learn.microsoft.com/style-guide/checklists/grammar-and-parts-of-speech-checklist), [Nouns and pronouns](https://learn.microsoft.com/style-guide/grammar/nouns-pronouns), [Apostrophes](https://learn.microsoft.com/style-guide/punctuation/apostrophes) | Agreement, modifiers, pronouns, possession, clear agency. General grammar supplemented by original examples. |
| S04 | Google, [Dates and times](https://developers.google.com/style/dates-times) | Four-digit years, month names, mid-sentence punctuation, clarity. |
| S05 | GOV.UK, [A to Z style guide](https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/style-guides/a-to-z-style-guide/) | UK public writing conventions for numerals, dates, units, percentages. Its house-specific choices are not universal mandates. |
| S06 | Mailchimp Content Style Guide, [Grammar and mechanics](https://styleguide.mailchimp.com/grammar-and-mechanics/), [Voice and tone](https://styleguide.mailchimp.com/voice-and-tone/), [Principles and summary](https://styleguide.mailchimp.com/tldr/) | Digital product and marketing tone, mechanics, audience, scanning, concise and friendly writing. Mailchimp's choices are its house style. |
| S07 | Google, [Numbers](https://developers.google.com/style/numbers) | Numerical clarity and value-unit formatting; exact formats depend on domain. |
| S08 | Google, [Write for a global audience](https://developers.google.com/style/translation), [Write inclusive documentation](https://developers.google.com/style/inclusive-documentation) | Localization, stable terminology, global context, respectful examples, avoiding unsupported subjective language. |
| S09 | W3C Web Accessibility Initiative, [Writing for web accessibility](https://www.w3.org/WAI/tips/writing/) | Descriptive page titles/headings, meaningful links, appropriate instructions, useful text alternatives. |
| S10 | GOV.UK, [Use clear language](https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/writing-guidelines/clear-language/) | Plain English for a broad audience, including specialists. |
| S11 | Google, [Commas](https://developers.google.com/style/commas), [Quotation marks](https://developers.google.com/style/quotation-marks), [Hyphens](https://developers.google.com/style/hyphens), [Dashes](https://developers.google.com/style/dashes) | Serial commas, quotation and dash choices, technical literals. Google uses ASCII quotation marks in technical documentation and hyphens for numerical ranges; polished prose in this skill uses typographic marks/en dashes where appropriate. |
| S12 | Microsoft, [Writing tips for global communications](https://learn.microsoft.com/style-guide/global-communications/writing-tips) and [Grammar and parts of speech](https://learn.microsoft.com/style-guide/grammar/grammar-and-parts-of-speech) | Global clarity, grammar and consistency. Locale-specific word examples in this package are reference examples rather than direct source quotes. |

For an explicitly requested publication style, use the actual applicable edition of its guide where available: e.g. AP Stylebook, The Chicago Manual of Style, Oxford style, APA, a journal or a customer style book. Those were not exhaustively reviewed here, and this rule base does not claim compliance with any of them. Verify dictionary-dependent usage when necessary.

## Research and detection

| ID | Source | Supports / limits |
|---|---|---|
| S13 | Kobak et al., 2025, [Delving into LLM-assisted writing in biomedical publications through excess vocabulary](https://pubmed.ncbi.nlm.nih.gov/40601754/), Science Advances, doi:10.1126/sciadv.adt3813 | Corpus-scale frequency shifts in 15+ million PubMed abstracts, not proof derived from particular words in individual documents. |
| S14 | Mitchell et al., 2023, [DetectGPT: Zero-Shot Machine-Generated Text Detection using Probability Curvature](https://proceedings.mlr.press/v202/mitchell23a.html), ICML/PMLR | Research into model-likelihood curvature; not a specification for commercial detectors. |
| S15 | Kirchenbauer et al., 2023, [A Watermark for Large Language Models](https://arxiv.org/abs/2301.10226) and [On the Reliability of Watermarks for Large Language Models](https://arxiv.org/abs/2306.04634) | Research on statistical generation signatures and limitations; not a universal mark in all generated text. |
| S16 | GPTZero Support, [How do I interpret burstiness or perplexity?](https://support.gptzero.me/articles/9585228410-how-do-i-interpret-burstiness-or-perplexity/) (updated 24 July 2026) | Historical use of those signals and company's stated change of architecture in autumn 2023. |
| S17 | Adam et al., 2026, [GPTZero: Robust Detection of LLM-Generated Texts](https://arxiv.org/abs/2602.13042) | Vendor-authored technical report describing learned, hierarchical detection; performance claims depend on evaluations and are not a guarantee. |
| S18 | Turnitin Guides, [Using the AI Writing Report](https://guides.turnitin.com/hc/en-us/articles/22774058814093-Using-the-AI-Writing-Report) | Product-specific report interpretation; warns against relying solely on classifier for adverse action. |
| S19 | OpenAI, [New AI classifier for indicating AI-written text](https://openai.com/index/new-ai-classifier-for-indicating-ai-written-text/) (2023, withdrawal update July 20) | Historical classifier withdrawal due to poor accuracy; does not describe unrelated current products. |
| S20 | Liang et al., 2023, [GPT detectors are biased against non-native English writers](https://pubmed.ncbi.nlm.nih.gov/37521038/), Patterns | Empirical evidence of misclassification in tested conditions; cautions about fairness and generalization. |
| S21 | Sadasivan et al., 2023, [Can AI-Generated Text be Reliably Detected?](https://arxiv.org/abs/2303.11156) | Robustness research and theoretical limits in specified settings; not a product test of all modern detectors. |
| S22 | Copyleaks, [Release notes](https://copyleaks.com/release-notes), AI Insights entry dated October 29, 2024 | Describes AI-to-human phrase frequency ratios as part of a reviewer-facing feature. Does not disclose the complete detector. |
| S23 | Copyleaks, [AI Detector testing methodology](https://copyleaks.com/ai-detector/testing-methodology) | Vendor evaluation design and classification metrics; performance depends on corpus and model. |
| S24 | Originality.ai, [Human-written content flagged as AI: What to do next](https://help.originality.ai/en/article/human-written-content-flagged-as-ai-what-to-do-next-fa4sd3/) | Explains that its score is not the percent of words generated by AI; identifies contexts affecting uncertain results. |
| S25 | Winston AI, [How do AI detectors work?](https://help.gowinston.ai/understanding-ai-detection/how-do-ai-detectors-work) | Vendor score/map interpretation and text length, type, editing, language limitations. |
| S26 | ZeroGPT, [DeepAnalyse technology](https://www.zerogpt.com/deep-analyse) | Vendor description of multistage text analysis; internal weights undisclosed. |
| S27 | Google Search Central, [Guidance on generative AI content](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content/) and [Spam policies](https://developers.google.com/search/docs/essentials/spam-policies) | Distinguishes reader value and scaled content abuse from a generic authorship verdict. |

## Explicit decisions in this skill

- Sentence case across all new titles and UI text, including editorial and marketing headings. Preserve exact official names and publication conventions when required. Default to lowercasing a continuation after a colon in a heading.
- US English is the default; preserve valid variants or honor explicit locale. Serial comma by default in all variants unless the required guide says otherwise.
- Polished prose uses typographic punctuation. Developer text supports ASCII and literal preservation. Prefer en dashes for compact ranges and “to” in prose.
- Use digits for metrics, data, concise UI, dates and units; spell out small ordinary prose counts by default. Domain rules take precedence.
- AI-style patterns are an original editorial checklist, not research-validated predictors or rules for fooling detection systems. No exhaustive, universal detector-feature blacklist exists.
- Source text is summarized, not copied. Examples and case data are invented for instruction only. Official third-party documents and trademarks remain their respective owners' material.
