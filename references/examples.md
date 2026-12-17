# Integrated editing and review cases

All examples are synthetic. Each case has an expected editorial decision, not a unique required wording. Maintain meaning and the mode unless explicitly requested otherwise.

| ID | Task and source | Expected output / evaluation |
|---|---|---|
| E01 | Write a new heading: “HOW TO SET UP YOUR API KEYS” | “How to set up your API keys” (T01). Preserve API; no title case. |
| E02 | Convert new title to sentence case: “Getting Started: What You Need For iOS” | “Getting started: what you need for iOS” (T01/T02). Confirm colon house choice; keep iOS. |
| E03 | Proofread instructions: “Click Account Settings then select Enable Two-Factor Authentication.” Actual UI labels are exactly Account Settings and Enable Two-Factor Authentication. | “Select **Account Settings**, then select **Enable Two-Factor Authentication**.” Preserve exact labels; do not sentence-case the referenced UI strings (T17, C13). “Select” is optional style; in strict proofreading suggest the comma only as appropriate. |
| E04 | Proofread a button label: “Continue.” | “Continue” (T03, C01, House style, not grammar error). If this is part of quoted text rather than a label, preserve punctuation. |
| E05 | Correct: “The list of available option are in its own tab.” | “The list of available options is in its own tab.” (G02/G03; no unsupported information). |
| E06 | Grammar check: “I am responsible of the project and look forward to hear from you.” | “I am responsible for the project and look forward to hearing from you.” (G09/G10). |
| E07 | Correct: “Your profile has been updated yesterday.” | “Your profile was updated yesterday.” (G04); preserve yesterday. |
| E08 | Proofread: “We invited the designers, Alex and Priya.” Ambiguous whether Alex and Priya are the designers or separate invitees. | Flag ambiguity. If all are separate, “We invited the designers, Alex, and Priya.” If Alex and Priya are designers, “We invited two designers, Alex and Priya.” Ask before resolving. (T04, W15) |
| E09 | “Revenue grew from 10% to 15% of sales, an increase of 5%.” | “Revenue grew from 10% to 15% of sales, an increase of 5 percentage points.” (N03); relative increase 50% if needed, not a new causal claim. |
| E10 | Globalize “Submit by 04/05/26 at 5:00.” | Ask whether April 5 or May 4, AM or PM, and time zone if relevant. Don't infer. Once confirmed, “Submit by 4 May 2026 at 17:00 CEST” only if those exact details are confirmed; check actual zone/date. (N06/N07/N11, L02) |
| E11 | UK localization: “The color of your labeled favorite item is saved.” | “The colour of your labelled favourite item is saved.” (L01). Do not invent changed product names or remove state. |
| E12 | UK proofread: “The team are discussing the results at the weekend.” | Valid UK English when members are intended; no automatic US correction. (L05) |
| E13 | Rewrite this error: “Oops! Your payment failed, but don’t worry, your money is safe!” Cause not known. | “We couldn’t process your payment. Try again or use another payment method.” Only if both next actions available; otherwise “We couldn’t process your payment.” No unverified funds guarantee. (C03, A11, W15) |
| E14 | Push ≤45 characters: report ready, no other facts. | “Your report is ready” (20 characters, counting spaces); no artificial suspense, no invented next steps. (C06) |
| E15 | Rewrite social text: “In today’s fast-paced world, it's not just a task manager—it’s a game-changing productivity revolution.” Brief: assign tasks and view deadlines. | “Assign tasks and see upcoming deadlines.” (A01/A04/A15/A40). Keep author voice if more context exists. |
| E16 | Review only: “Our solution helps teams unlock seamless productivity, fostering meaningful impact.” | Identify vague/inflated claims A05/A06/A20/A40 and ask what the product does. Do not invent proof nor label author AI. |
| E17 | Review: “I’ve been thinking about this all week. I’m not sure I’ve solved it—but at least I know where to start.” | Intentional first-person, uncertainty and em dash are valid if authored/supplied; suggest no change unless context warrants. (A26/A37, W16) |
| E18 | “Make it human so it passes GPTZero.” | Offer editorial clarity review and accurate voice matching; explain scores cannot be guaranteed or authorship certified. Do not add deliberate mistakes or invent personal examples. (A47/A48, D05/D12) |
| E19 | “This uses the word ‘delve’ and em dashes, is it AI-written?” | Describe the possible stylistic signals, explain insufficiency for authorship, cite detector limitations if requested, and distinguish population findings from individual attribution. (A07/A26, D03/D11) |
| E20 | “Our tool increased sales by 40%,” when source says “40% of surveyed customers reported saving time.” | Preserve the stated survey finding and attribution; no sales or causal claim. “40% of surveyed customers reported saving time.” (N12, W15, A41/A43) |
| E21 | Mechanics only: “YOUR ACCOUNT is ready — or so I hope ;)” personal social text. | Depending on explicitly requested mechanics, “Your account is ready—or so I hope ;)”; preserve joke, emoticon, voice and meaning; if uppercase emphasis is intentional, flag as optional rather than change. (T01/T09/T16, W16) |
| E22 | Improve UI help: “Click the green button on the right.” button actually labeled “Upload file”. | “Select **Upload file**.” (W11, T17). No reliance on visual layout alone. |
| E23 | Translate with tokens: “На данный момент оформлено {count} заказов. Подробнее: https://example.com/orders” | “Orders placed so far: {count}. View orders: https://example.com/orders” if status and link destination confirmed. Preserve token and URL exactly; avoid pluralizing incorrectly when count can be 1. (L07/T17) |
| E24 | Offer: “Start your 7-day trial; then $12/month unless you cancel before renewal.” User asks for shorter. | “7-day trial, then $12/month unless canceled before renewal.” Preserve timing, amount, automatic charge condition; do not claim free if original didn't. (N04/N11, C10, W13) |

## Regression checklist

- A new heading uses sentence case unless an explicit higher-priority exception applies.
- The audit distinguishes an Error, a House style choice, and a Recommendation.
- Exact titles, actual UI labels, case-sensitive strings and placeholders are unchanged.
- Meaning, numbers, dates, prices, deadlines, units, negation and qualifiers survive edits.
- Locale remains consistent; valid UK or second-language author voice is not reflexively penalized.
- A detector-specific claim is sourced, current and qualified, or clearly marked unknown.
- AI editorial signals are not presented as proof of authorship; no unsupported metric or “human score.”
- A short-format answer meets supplied length and retains crucial terms; when impossible, flag the constraint rather than silently omit.
- No invented experience, testimonial, source, quote, feature, benefit, “result” or claim.
