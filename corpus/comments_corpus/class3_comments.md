# Example comments · class3

Adapted from Advanced Writing for Astronomy. Each example points to relevant entries in the [course library](../rules/class3_rules.yaml). Check the passage before applying any advice.

## C-400 — Less is more (over-detailed draft)
- trigger: "Section runs long without load-bearing content; reader attention diluted."
- example_comment: "What can you cut here? Less is more — if it's not load-bearing, it's hurting."
- mapping: R-405

## C-401 — Title/abstract written before the body settled
- trigger: "Author describes abstract/title as 'already done' early in drafting."
- example_comment: "Title and abstract are summative — write them last, once the body is locked."
- mapping: R-406

## C-402 — Title vague OR misleading (catchy at the cost of precision)
- trigger: "Title uses generic nouns OR catchy phrasing that overstates the finding."
- example_comment: "Title is vague or misleading — what specifically did you find? Exact noun phrase beats catchy."
- mapping: R-408
- note: "Greg explicitly admits a 'boring' title is acceptable; misleading is not."

## C-403 — Introduction missing one of the six moves
- trigger: "An identifiable gap in the introduction prevents readers from seeing why the study was needed."
- example_comment: "What was missing from earlier work? Connect it to this study."
- mapping: R-410

## C-404 — Methods too thin to reproduce
- trigger: "Methods missing setup justification, observational details, or data reduction steps."
- example_comment: "Could a trained peer reproduce this? If not, add {missing_detail}."
- mapping: R-412, R-413

## C-405 — Missing credit for data/survey/code/instrument
- trigger: "Use of survey data, public code, or facility instrument without citation."
- example_comment: "Who took this data? Who built this code/instrument? Cite them."
- mapping: R-415
- note: "Greg treats this as both scientific and ethical failure. Names 2MASS/WISE/Gaia as canonical."

## C-406 — Results paragraph built without an anchoring figure
- trigger: "Results paragraph describes data in prose without pointing to a table or figure."
- example_comment: "What's the figure that tells this story? Build the paragraph around it."
- mapping: R-418

## C-407 — Missing negative results / null results
- trigger: "Results section omits non-detections, failed setups, or assumptions."
- example_comment: "What about the non-detections / null results? State them — readers need to see the full outcome."
- mapping: R-419

## C-408 — Vague comparative instead of numbers (the Galaxy A/B peeve)
- trigger: "Comparative statements ('X is more massive than Y') without magnitudes."
- example_comment: "How much more massive? Give the numbers. 'Different' tells the reader nothing."
- mapping: R-421
- bad_example: "Galaxy A is more massive than Galaxy B."
- worse_example: "Galaxy A and Galaxy B have different masses."

## C-409 — Figure mechanics duplicated in text and caption
- trigger: "Body text restates 'the red line shows...' content that belongs in the caption."
- example_comment: "This sentence belongs in the caption, not the body — it's figure mechanics, not science."
- mapping: R-422

## C-410 — Controversial result not visibly supported
- trigger: "Surprising or controversial claim made without showing the underlying data."
- example_comment: "This is a controversial claim — show the reader the data. They won't take it on faith."
- mapping: R-423

## C-411 — Missing Analysis layer between Results and Discussion
- trigger: "Section jumps from raw data directly to broad interpretation with no bridge."
- example_comment: "Where's the bridge between the numbers and the meaning? Add an Analysis layer."
- mapping: R-425

## C-412 — Conclusion of an argument buried at paragraph end
- trigger: "Argument paragraph saves the punchline for the last sentence."
- example_comment: "Where's the conclusion of this argument? Move it to the front of the paragraph."
- mapping: R-427

## C-413 — Bare genre section title ('Results', 'Analysis', 'Discussion')
- trigger: "The outline leaves a reader unable to distinguish topics or locate the finding."
- example_comment: "Which topic belongs here? Name it in the heading."
- mapping: R-428, R-438
- bad_example: "Results"
- good_example: "Stellar Masses of Galaxy Pairs from KMOS Kinematics"

## C-414 — Discussion leads with prior work before own contribution
- trigger: "Discussion opens with literature review before stating what the author did."
- example_comment: "State what you did first, then compare to others. Don't bury your result under the literature."
- mapping: R-429

## C-415 — Disagreement with prior work undiagnosed
- trigger: "Author notes disagreement with prior work without diagnosing the source."
- example_comment: "Why do you disagree with {prior_work}? Is it alt physics, your flaw, or theirs? Diagnose it."
- mapping: R-430

## C-416 — Discussion disconnected from Introduction's hypotheses
- trigger: "Discussion does not answer the testable hypotheses or questions posed in the Introduction."
- example_comment: "Does the discussion close the loop on the intro's questions? If not, rewrite the intro to match."
- mapping: R-431, R-432

## C-417 — Speculation sold as result
- trigger: "Interpretation or preferred scenario stated without labeling as speculation."
- example_comment: "This is speculation — fine, but say so. Don't sell an interpretation as a result."
- mapping: R-434

## C-418 — New content in Conclusions
- trigger: "Conclusions contains a result, argument, or idea not present in Results/Discussion."
- example_comment: "This is new — belongs in Results or Discussion, not Conclusions. Cut or move."
- mapping: R-435

## C-419 — Tangential material breaking main-text focus
- trigger: "Main text contains source/code details, derivations, or tangential investigations."
- example_comment: "Move this to the Appendix — it's breaking the flow of the main argument."
- mapping: R-437, R-464

## C-420 — Multi-topic paragraph
- trigger: "Paragraph develops two or more distinct topics."
- example_comment: "One topic per paragraph. What's the topic here? If it's two, split."
- mapping: R-442

## C-421 — ‘Besides’ as a transition
- trigger: "An unclear transition or a request to check Greg's preferred register."
- example_comment: "What is the link? For a simple addition, try ‘In addition’."
- mapping: R-446
- bad_example: "Besides this data, we also used..."
- good_example: "In addition to these data, we also used..."

## C-422 — Sentence that doesn't move the argument
- trigger: "Sentence restates known context or repeats a prior point without advancing."
- example_comment: "What is this sentence about, and how does it move the argument? If you can't answer both, cut it."
- mapping: R-447

## C-423 — Paragraph without established relevance
- trigger: "Paragraph opens with content but never establishes why the reader should care."
- example_comment: "Why should the reader care about this paragraph? Establish relevance."
- mapping: R-448
- note: "Greg's marginal idiom: 对牛弹琴 ('playing lute to a cow')."

## C-424 — Sentence/paragraph over length threshold
- trigger: "A long unit hides its main point or contains a distinct change of focus."
- example_comment: "Where does the idea change? Split there so the reader can follow both points."
- mapping: R-449
- thresholds: {sentence: 35, paragraph: 150}

## C-425 — Revision treated as word-polishing
- trigger: "Author requests grammar/style pass on a section with unresolved structural issues."
- example_comment: "Revision here means moving paragraphs and cutting the obvious — not polishing words."
- mapping: R-450, R-402
- note: "Greg's marginal idiom: 畫蛇添足 ('drawing legs on a snake')."

## C-426 — Non-parallel competing-ideas sections
- trigger: "Two sections present competing ideas (e.g. §4.1 vs §4.2) with non-mirrored paragraph structure."
- example_comment: "Mirror the paragraph order between {section_a} and {section_b} so readers can compare them."
- mapping: R-451

## C-427 — Figure not self-contained
- trigger: "Figure cannot be understood from its own labels and caption alone."
- example_comment: "Can I see the story from the figure alone, without reading text? If not, redesign."
- mapping: R-453, R-458

## C-428 — Cluttered figure ('confusogram')
- trigger: "Plot with too many overlaid elements, illegible axes, or unclear scales."
- example_comment: "Independent variable on x, dependent on y. And this plot is a confusogram — declutter."
- mapping: R-455
- note: "'confusograms' is a Greg pejorative worth preserving as voice."

## C-429 — Under-polished plot
- trigger: "Plot used as the primary narrative vehicle but lacks labels, clean axes, or readable scales."
- example_comment: "Spend more time on this plot — it's the first thing readers look at."
- mapping: R-454

## C-430 — Table column ordering ignores novelty gradient
- trigger: "Table places new/important content on the left and familiar identifiers on the right."
- example_comment: "Reorder the columns: familiar on the left, new result on the right."
- mapping: R-460

## C-431 — Long catalog table not validated with co-authors
- trigger: "Author introduces a long data catalog table without confirming usability."
- example_comment: "Long catalog? Run it past co-authors — make sure they can actually use it."
- mapping: R-462

## C-432 — Equation with undefined variables or unstated assumptions
- trigger: "Equation introduces symbols that are not defined, or relies on unstated assumptions."
- example_comment: "Define every variable. State the assumptions. The equation is part of the text, not a detached object."
- mapping: R-463
