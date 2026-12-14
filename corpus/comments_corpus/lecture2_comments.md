# Example comments · lecture2

Adapted from Advanced Writing for Astronomy. Each example points to relevant entries in the [course library](../rules/lecture2_rules.yaml). Check the passage before applying any advice.

## C-L02-001 — Repetitive transitions
- trigger: "Uniform transitions obscure a specific logical connection."
- example_comment: "How does this sentence follow from the previous finding?"
- mapping: R-L02-001
- note: "Connective choices alone cannot identify an author or a writing tool."

## C-L02-002 — Ambiguous demonstrative pronoun
- trigger: "'This is why...' / 'It is...' where the antecedent is multi-sentence-spanning or unclear."
- example_comment: "What does 'this' refer to? LLMs pass this as grammatical; advisors won't. Spell out the antecedent."
- mapping: R-L02-002
- note: "Greg's go-to example of an astronomy-specific style issue that general LLMs miss."

## C-L02-003 — Subsection too long
- trigger: "Subsection exceeding ~6 paragraphs without break; full-page text blocks."
- example_comment: "This subsection is X paragraphs — split it. 3–6 is the comfortable range; 10+ is very rare. Subsection breaks help the reader see the argument outline."
- mapping: R-L02-009, R-L02-010
- note: "Reinforces class4 paragraph rules with the explicit 3–6 number."

## C-L02-004 — Vague comparative
- trigger: "Comparatives without magnitudes: 'more massive', 'larger', 'faster', 'higher'."
- example_comment: "How much more? Give the number."
- mapping: R-L02-011

## C-L02-005 — Direction-ambiguous comparison
- trigger: "'A and B have different X' / 'differ in X' / 'show variation in X' where direction matters."
- example_comment: "Which one is more? 'Different masses' is worse than 'A is more massive than B' — at least there the reader knows direction."
- mapping: R-L02-012

## C-L02-006 — Caption–text duplication
- trigger: "Figure descriptive sentences ('the red line shows X') duplicated in text and caption."
- example_comment: "Visual details go in the caption; scientific description goes in the text. Don't duplicate."
- mapping: R-L02-013
- note: "Greg acknowledges advisors differ here. Mark as preference."

## C-L02-007 — Controversial result with weak figure
- trigger: "Surprising or consensus-challenging claim where the corresponding figure is cluttered, low-contrast, or hard to read."
- example_comment: "This is a controversial result. The figure must carry the claim — make it clear and convincing. Readers won't believe surprising claims they can't see."
- mapping: R-L02-014
- note: "Greg frames this as a credibility issue — readers remember untrustworthy authors."

## C-L02-008 — Important figure symbol rendered faint
- trigger: "Figure where the highlighted/discussed data series is rendered small, faint, low-contrast, or hidden behind other elements."
- example_comment: "If these points matter, render them prominently. If they're ancillary, fine. Right now the reader's eye won't pick them up — that's a mistake."
- mapping: R-L02-015

## C-L02-009 — Figure not self-contained
- trigger: "Figure whose caption + axes don't convey the story; reader must read text to understand what they're looking at."
- example_comment: "Will a figure-only reader get the story? About 80% of readers navigate by figures alone — this figure needs to stand on its own."
- mapping: R-L02-016

## C-L02-010 — Missing survey/code citation
- trigger: "Use of Gaia / WISE / SDSS / DESI / Athena++ / Astropy / emcee / Lomb–Scargle etc. without citation."
- example_comment: "Cite the survey / code authors. Surveys need citation counts to justify next-generation funding; code authors need them for jobs."
- mapping: R-L02-017
- note: "Reinforces R-024 with the community-funding rationale. Greg is especially firm on this."

## C-L02-011 — Observations missing critical setup
- trigger: "Observations section without seeing / PSF / beam shape / resolution / data-reduction details."
- example_comment: "What's the seeing / PSF / beam shape here? Most readers skip this section, but when it matters (e.g., separating AGN from stellar light), they need to be able to find it."
- mapping: R-L02-018

## C-L02-012 — Interpretation in Results
- trigger: "Sentences in Results that begin 'This suggests...', 'This implies...', 'This is consistent with...'."
- example_comment: "This is interpretation — belongs in Analysis or Discussion. Results stays data-only. Strip these during editing."
- mapping: R-L02-020

## C-L02-013 — Results cites others' science
- trigger: "Citations in Results section that aren't methods citations (Lomb–Scargle, MCMC/Foreman-Mackey, etc.)."
- example_comment: "Citing others' science in Results muddles the data presentation. Methods citations only here."
- mapping: R-L02-021

## C-L02-014 — Results not split into subsections
- trigger: "Long Results section without topic-based subsection breaks."
- example_comment: "Split Results into subsections by topic — one subsection per result. Readers navigate to what they care about."
- mapping: R-L02-022

## C-L02-015 — Discussion doesn't answer Introduction's questions
- trigger: "Discussion answers questions the Introduction didn't pose, or vice versa."
- example_comment: "The Discussion answers X, but the Introduction didn't pose X. Rewrite one so they line up — the Intro–Discussion pair is the paper's argument."
- mapping: R-L02-024

## C-L02-016 — Speculation unlabeled
- trigger: "Speculative content earlier in Discussion without 'we speculate' / 'one possibility' / 'this may' framing; speculation presented with result-like confidence."
- example_comment: "This is speculation — fine, but say so. Don't sell an interpretation as a result. Speculation belongs at the end of Discussion, clearly labeled."
- mapping: R-L02-026
- note: "Reinforces R-033."

## C-L02-017 — Conclusions missing limitations
- trigger: "Conclusions section without a limitations/caveats paragraph; Conclusions that read as pure summary."
- example_comment: "Every paper makes assumptions. State them. If you don't, readers will mentally criticize — and they'll remember. Stating them turns criticism into acknowledged scope."
- mapping: R-L02-027

## C-L02-018 — Long Introduction (first-paper syndrome)
- trigger: "Introduction >1500 words in a standard paper; multiple background paragraphs not directly setting up the contribution."
- example_comment: "This Introduction runs long. First papers often over-include background. Cut to what the reader actually needs to set up the contribution."
- mapping: R-L02-028

## C-L02-019 — Paragraph opening with throat-clearing
- trigger: "Paragraphs opening with background / definition / others' work instead of the topic; first sentence that doesn't forecast what the paragraph concludes."
- example_comment: "Lead with the topic. First sentence should signal what this paragraph is about — readers skim by reading first sentences."
- mapping: R-L02-030

## C-L02-020 — Important material placed late
- trigger: "Key results, definitions, or novel contributions in mid-or-late paragraph positions; important caveats buried at section end."
- example_comment: "Move this up. Position signals importance — low placement tells readers it's not important, and they'll skip it."
- mapping: R-L02-031
