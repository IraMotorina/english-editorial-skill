# AI writing patterns and editorial quality

Use this catalogue to diagnose formulaic, implausible, or low-information English in **any** draft, regardless of who produced it. Labels A01–A48 identify review prompts, not proof of AI authorship. None of these phrases, punctuation marks or styles is banned. Apply a change only if it serves the reader, preserves truth and the author's intent, and is permitted by the task.

- [Words and stock lines](#words-and-stock-lines-a01a14)
- [Sentence patterns and rhetoric](#sentence-patterns-and-rhetoric-a15a26)
- [Paragraphs, structure and tone](#paragraphs-structure-and-tone-a27a39)
- [Meaning, sourcing and authenticity](#meaning-sourcing-and-authenticity-a40a48)
- [Review and rewrite procedure](#review-and-rewrite-procedure)

Research finds population-level changes in style vocabulary in particular corpora (see S13); it does not establish a universal list of AI words. The patterns here are original editorial examples and hypotheses, not a reverse-engineered detector feature list. See [ai-detection.md](ai-detection.md) for documented detection methods and boundaries.

## Words and stock lines (A01–A14)

| ID | Watch for | Why / original example and revision | Keep when |
|---|---|---|---|
| A01 | Empty scene-setting: “in today’s fast-paced world,” “in the ever-evolving landscape,” “in the digital age,” “now more than ever” | Delays information. “In today’s fast-paced world, managing invoices can be challenging.” → “Create and track invoices in one place.” (if supported) | A genuine historical comparison or context matters. |
| A02 | Ceremonial openings: “Let's dive in,” “Let's unpack,” “Without further ado,” “In this article, we will explore,” “Here's the thing” | “Let's dive into how to reset your password.” → “Reset your password” followed by steps. | The transition fits an actual conversation or teaching voice. |
| A03 | Overstated importance: “It is worth noting,” “It is crucial to understand,” “It cannot be overstated,” “At its core” | “It’s important to note that exports expire after 24 hours.” → “Exports expire after 24 hours.” | Explicit emphasis conveys a real risk or unusual priority. |
| A04 | Inflated innovation: revolutionary, groundbreaking, cutting-edge, next-generation, game-changing, transformative, disruptive | “Our game-changing invoice tool transforms your workflow.” → “Create recurring invoices.” (if supported) | A documented advance or attributed claim supports the description. |
| A05 | Generic performance adjectives: robust, comprehensive, seamless, effortless, streamlined, intuitive, powerful, scalable, flexible, frictionless, efficient | “Seamless onboarding” → “Set up your account in three steps” (only if specified). | Term has a precise technical meaning or evidence. |
| A06 | Capability verbs with no substance: unlock, empower, enable, elevate, harness, leverage, supercharge, optimize, maximize, revolutionize | “Unlock the potential of your data.” → “Filter and export your sales data.” (if supplied) | “Optimize” is a concrete mathematical or operational task; “enable” describes a feature. |
| A07 | Formal verbs used as ornament: delve, embark, navigate, foster, cultivate, facilitate, utilize, underscore, illuminate, elucidate, showcase, amplify, spearhead | “Delve into your purchase history.” → “View your purchase history.” | Meaning needs the specific verb: “navigate the site,” “foster trust.” |
| A08 | Abstract scenery and metaphor: landscape, realm, ecosystem, tapestry, journey, odyssey, maze, masterpiece, beacon, symphony, cornerstone, nexus, paradigm, testament | “The ever-changing realm of team collaboration” → “How teams share files.” | The metaphor is fresh, precise, or part of intentional creative style. |
| A09 | Inflated abstractions: synergy, alignment, value proposition, holistic approach, best practices, actionable insights, strategic framework, meaningful impact, thought leadership | “Get actionable insights into your audience.” → “See which emails readers opened.” (if available) | Defined term is useful in specialist context. |
| A10 | Unsupported outcome adjectives: measurable, proven, effective, exceptional, unparalleled, world-class, significant, remarkable, impactful | “Proven to improve conversions” → “Lets you test two subject lines” (if this is the only supplied capability). | Evidence supports the claim; “significant” can be a statistical term with context. |
| A11 | Empty reassurance: “Rest assured,” “We've got you covered,” “Your peace of mind is our priority,” “You're in good hands” | “Rest assured, your data is safe.” → “Your request is being reviewed.” (if this is the known state) | A genuine empathetic or relationship-based expression with supporting action. |
| A12 | Fake informality and borrowed internet tropes: “spoiler alert,” “plot twist,” “the real secret,” “unpopular opinion,” “nobody talks about this,” “let that sink in,” “here’s what nobody tells you” | “Plot twist: the dashboard was useful.” → “The dashboard helped us spot duplicate orders.” (if supplied) | Author uses it intentionally and the setup pays off. |
| A13 | Generic audience inclusions: “whether you're a beginner or a seasoned professional,” “for everyone,” “regardless of your needs” | “Whether you’re new or experienced, this guide is for you” → “This guide is for new account owners.” (if true) | The audience genuinely spans distinct levels and distinctions are meaningful. |
| A14 | Empty intensifiers and hedges: truly, incredibly, particularly, extremely, fundamentally, remarkably, notably, arguably, ultimately, generally speaking, potentially, might possibly | “An incredibly intuitive tool” → “An invoice editor.” | A real uncertainty, degree, qualification or personal emphasis is material. Never delete scientific/legal hedges merely for style. |

## Sentence patterns and rhetoric (A15–A26)

| ID | Watch for | Problem → revision | Keep when |
|---|---|---|---|
| A15 | Compulsive antithesis: “It’s not just X—it’s Y,” “not about X, but about Y,” “It’s more than X. It’s Y.” | “It’s not just a calendar—it’s a productivity revolution.” → “Share availability and book meetings.” (if supported) | Distinction genuinely clarifies a misconception. |
| A16 | Negative-to-positive fragments: “No X. No Y. Just Z.” / “Less X. More Y.” | “No friction. No hassle. Just growth.” → “Create an account without entering a card.” (if supplied) | Short campaign line is intentional, complete, and accurate. |
| A17 | Three-part formulas and manufactured triads | “Simplify, streamline, and supercharge your day” → “Automate recurring invoices.” | Three real, meaningful items belong in a series. |
| A18 | Double emphasis: “not only X but also Y”; “both X and Y alike”; “from X to Y and beyond” | “From sign-up to renewal and beyond” → “Manage sign-up and renewal.” (if scope is factual) | Genuine range or addition, with parallel grammar. |
| A19 | Repeated hypotaxis: every sentence “By doing X, you can Y”; “With X, you can Y” | “By using filters, you can find orders. By using search, you can find customers.” → “Filter orders or search for a customer.” | The cause and result matter; avoid deleting a necessary condition. |
| A20 | Inflated participial endings: “..., fostering X,” “..., ensuring Y,” “..., contributing to Z,” “..., paving the way for...” | “We added CSV export, ensuring complete control over your data.” → “We added CSV export.” | Relationship is specific and supported. |
| A21 | Abstract noun + copula: “X is a testament to Y,” “X serves as a reminder that,” “X stands as a beacon of...” | “This update is a testament to our dedication to usability.” → “This update adds keyboard navigation.” (if supplied) | Figurative language is meaningful in a genuine reflective essay. |
| A22 | Rhetorical question + immediate canned answer; “The result?” “The best part?” “What if I told you...?” | “The best part? It's easy.” → “Set up the tool without downloading software.” (if true) | The question creates a real conversational beat or helps navigation. |
| A23 | Mechanical transition adverbs: moreover, furthermore, additionally, in addition, consequently, therefore, nevertheless, hence | “Furthermore, the app also supports CSV.” → “The app also supports CSV.” | A genuine logical relationship needs explicit signaling. |
| A24 | False opposition / fake dialectic: “While X has merits, Y is equally important,” “On the one hand..., on the other hand...” | “While speed is important, quality is equally critical.” → “Check the totals before sending the invoice.” (if the task is verification) | The trade-off is real and supported, especially in analysis. |
| A25 | Same syntactic mold or overly symmetric cadence across sentences | “You can create... You can update... You can delete...” → “Create, update, or delete a draft.” | Repeated exact wording deliberately aids instruction or comparison. |
| A26 | Decorative punctuation cluster: repeated em dashes, colon hooks, semicolons, ellipses, parentheses and quoted buzzwords | “The process—simple yet powerful—is your gateway to success.” → “Submit the form to start.” (if supplied) | These marks have a legitimate grammatical or rhetorical function. Do not globally remove em dashes, smart quotes, semicolons or parentheses. |

## Paragraphs, structure and tone (A27–A39)

| ID | Watch for | Problem → revision | Keep when |
|---|---|---|---|
| A27 | Generic conclusion: “In conclusion,” “Ultimately,” “To sum up,” “The bottom line is,” “In summary” repeating the opening | End an instructional article with the last step or a meaningful next action instead of a paraphrased introduction. | A real synthesis helps a reader after complex analysis. |
| A28 | Repeating the same claim across heading, lead, body and closing | Heading “Faster exports,” lead “Export faster,” ending “Make exports faster.” → Keep one clear claim and provide the evidence or how-to. | Purposeful repetition in legal notices, summary boxes or accessible navigation serves a real need. |
| A29 | Template-driven structure: identical sections, always three bullets, every section has introduction + bullets + conclusion | Keep sections according to real questions, not a fixed count; turn a two-sentence answer into prose. | A repeated template supports product consistency, learning or comparisons. |
| A30 | Heading/label inflation: headings for single clauses; “Key takeaway,” “Why it matters,” “Pro tip,” “Final thoughts” with no new information | Remove label and write the information directly. | A genuine takeaway, warning, or navigation label earns its place. |
| A31 | Bold every lead-in, emoji on every bullet, decorative badges, title case everywhere | Use semantic heading structure and T01 sentence case; reserve emphasis for real priority. | Author's chosen social/design format uses it purposefully. |
| A32 | Excessive hedged balanced language and generic disclaimers | “While it’s essential to consider various factors, results may vary based on individual situations.” → State the actual relevant uncertainty, or remove if empty. | Required disclaimer, real uncertainty, safety or legal condition. |
| A33 | Over-polished monotone, uniform paragraph lengths, repeated sentence rhythms | Reorder or merge ideas naturally; let a short sentence stand when useful. | Consistency intentionally makes reference content or UI more usable. |
| A34 | Explanatory overkill: define familiar words, restate what heading says, explain trivial steps | Text beneath “Download receipt”: “This button allows you to download your receipt.” → “Download receipt.” | A new user truly needs context, e.g., file type or consequences. |
| A35 | Unrequested motivational ending or universal lesson | “Remember, every step is part of your journey to success!” → Remove after a task confirmation. | Matches the author's specific coaching voice and supports the reader. |
| A36 | Artificial friendliness, flattery, or therapeutic tone | “Amazing question! We totally understand how frustrating this must be!” → “I’m sorry the upload failed. Can you send the file type?” (if needed) | Sincere empathy tailored to the situation, not automatic cheerfulness. |
| A37 | Fake personal disclosure: invented anecdotes, “I learned this the hard way,” “I remember when,” “here’s my biggest lesson” | Ask the author for a real example; replace with a neutral observation if none supplied. | A verified or user-supplied first-person experience. |
| A38 | Generic social engagement bait: “Agree?” “Thoughts?” “What do you think?” “Let me know in the comments!” appended by default | A content-related question only if useful: “How does your team handle failed exports?” | Explicit audience/engagement goal or author's convention. |
| A39 | Meta-text leaking into deliverable: “Certainly! Here’s a revised version,” placeholders not requested, “As an AI language model,” offers to continue, markdown scaffolding | Return the draft itself. Keep notes or limitations separate. | Disclose AI assistance when required; a separate editor note is appropriate if requested. |

## Meaning, sourcing and authenticity (A40–A48)

| ID | Watch for | Correction | Keep / boundary |
|---|---|---|---|
| A40 | Low information density: many words, no actor, action, time, object or constraint | Identify what is known; replace vague claims with relevant supplied facts. If facts are missing, ask instead of inventing. | Introductory context may be useful for a novice audience. |
| A41 | Unsupported specifics, too-perfect examples, fabricated metrics, references or quotes | Check each name, figure, quote, URL and claim. Label synthetic examples; never fabricate a citation or personal story. | Real specifics with traceable evidence remain valuable. |
| A42 | Generic authority claims: “studies show,” “experts agree,” “research proves,” “industry-leading” | Name the actual source and limit the claim to its findings, or remove the attribution and mark as unverified. | Properly attributed and qualified findings. |
| A43 | Synthesis that changes uncertainty: “may help” becomes “will transform”; association becomes causation | Restore modality and scope; keep data and caveats next to claims. | Strong conclusions with matching source evidence. |
| A44 | Synonym churn: change a defined term simply for variety (profile → account → dashboard) | Use the exact term consistently; distinguish actual entities. | Use synonyms where they genuinely differ or in creative prose. |
| A45 | Audience mismatch or generic all-purpose copy | Identify knowledge level, context and real task. Remove beginner explanation for expert copy, or explain prerequisites for novice copy. | Shared content genuinely serves multiple audiences. |
| A46 | Calques, unusual collocations and word salads | Choose natural English that preserves meaning: “make a research” → “conduct research”; “deeply comprehensive solution” → name the tool. | Don't punish legitimate second-language usage, dialect, or deliberate register. |
| A47 | Formulaic compliance with surface form at expense of meaning: artificial errors, random slang, sentence-length quotas, unusual synonym substitutions | Edit for clear meaning and voice. Do not manufacture typos, false memoir details, obfuscation or random variation to influence detector scores. | Intentional informal style or dialect in the original should not be “corrected” merely to standardize it. |
| A48 | Falsely implying a text is human-written or unassisted | Disclose AI involvement when policy or assignment requires it; distinguish drafting, editing, translation, and human decision-making. Do not assert authorship based on style. | A factually supported statement about the actual workflow. |

## Review and rewrite procedure

1. Determine whether the writer asked for writing quality, proofreading, voice matching, or an authorship question. For the last, read the detection guide and report limitations.
2. Mark only observable passages. Identify a specific communicative harm (empty claim, repetitive syntax, unsupported specificity, implausible tone, wrong audience) and its relevant rule ID. Do not tally a “human score,” equate unusual words to AI, or apply a blacklist.
3. Retain core claims, constraints, genuine author voice, evidence, and valid specialist terminology. Make the smallest improvement that fixes the observed issue. Prefer concrete evidence from the brief over decorative replacements.
4. Read the text as its intended audience. Does each paragraph advance the message? Is tone appropriate? Does formatting help? Are there material missing facts? Can the reader act?
5. Return the revised text or issue list, depending on requested mode. If the user specifically asks what sounds formulaic, explain the effect and alternatives. Don't imply reliable authorship detection from this review.

Illustrative review:
- Draft: “In today’s fast-paced landscape, our innovative solution doesn't just help teams—it empowers them to unlock seamless productivity.”
- Observations: empty opening (A01), inflated adjectives/verbs (A04/A06), forced opposition and unsupported claims (A15/A40).
- Ask: what exactly can the product do, for whom?
- If the brief states only that teams assign tasks and view deadlines, use: “Assign tasks and see upcoming deadlines in one shared workspace.”
- Do not invent time saved or claim it reads as human-authored.
