# Example comments · class7b

Adapted from Advanced Writing for Astronomy. Each example points to relevant entries in the [course library](../rules/class7b_rules.yaml). Check the passage before applying any advice.

## C-700 — Duke-triad diagnostic (recap framing)
- trigger: "Sentence violates one of: action in noun, agent not in subject, subject and verb separated."
- example_comment: "Three Duke rules: actions in verbs, characters in subjects, subjects near verbs. Which one is this sentence breaking?"
- mapping: R-700
- overlaps: [R-200]

## C-701 — Nominalization hides the action
- trigger: "Sentence uses a noun formed from a verb (regulation, analysis, investigation, performance) where a verb would carry the action."
- example_comment: "Verbs should be actions! 'Performed an analysis' -> 'analyzed'."
- mapping: R-701
- overlaps: [R-201]
- note: "class7b preserves the slogan 'Verbs should be actions!' verbatim."

## C-702 — Weak verb + nominalization (make/get/have/do/take)
- trigger: "Light verb (make/get/have/do/take) followed by a noun formed from a verb (adjustment, conclusion, investigation, announcement)."
- example_comment: "Weak verb + nominalization. Find the verb hidden in that noun and use it."
- mapping: R-702
- diagnostic_verbs: [make, get, have, do, take]
- note: "class7b-specific concrete blacklist on p14. Greg frames this as an 'inexperienced writer' marker."

## C-703 — Agent buried (who? / what?)
- trigger: "Passive clause with 'by ...' agent; 'There are ...' opener with no real subject; abstract noun ('the decision', 'the cause', 'reasons') used as a pseudo-subject."
- example_comment: "Who's the agent here? Ask 'who?' or 'what?' and put the answer in the subject."
- mapping: R-703
- overlaps: [R-204]

## C-704 — Science is not the subject
- trigger: "Sentence describes a physical system's behavior but the system is buried in a prepositional phrase or by-clause rather than serving as the grammatical subject."
- example_comment: "Let the science be the subject. Who's doing the action here? Make that the subject."
- mapping: R-704
- overlaps: [R-204]
- note: "Greg's astronomy-specific reframing. Also flags reflexive filler like 'themselves' as a follow-on cleanup."

## C-705 — Subject jumping between sentences
- trigger: "Consecutive sentences in a paragraph have unrelated grammatical subjects with no intentional topic shift."
- example_comment: "Highlight your subjects. Are they jumping around or shifting on purpose?"
- mapping: R-705
- overlaps: [R-205, R-206]

## C-706 — Subject-verb gap too wide
- trigger: "Long modifying phrase or list of nominalizations between the subject and the main verb."
- example_comment: "Subject and verb too far apart. Move them together."
- mapping: R-706
- overlaps: [R-207]
- note: "Greg presents both passive and active rewrites; active is preferred when an agent exists."

## C-707 — Expletive opener widens subject-verb gap
- trigger: "Sentence opens with 'There are/is ...' or 'It is thought/known that ...' before the real subject appears."
- example_comment: "Gap between subject and verb is too wide. Drop the expletive opener or compress the modifying phrase."
- mapping: R-707
- overlaps: [R-208]
- astronomy_examples:
  - "There are some surprising findings ..." -> "Some findings ... are surprising."
  - "It is thought that these galaxies formed ..." -> "These galaxies are thought to have formed ..."
  - "The star formation rates of these galaxies suggest ..." -> "Their star formation rates suggest ..."
- closing_aphorism: "the reader will lose the thread of your sentence"

## C-708 — New information first (no backwards link)
- trigger: "Sentence opens with an unfamiliar concept not referenced in prior sentences."
- example_comment: "New info goes last. Start the sentence with something the reader already knows."
- mapping: R-708
- overlaps: [R-211]

## C-709 — Introduction opens with new information
- trigger: "First sentence of the Introduction assumes prior familiarity the reader does not yet have."
- example_comment: "First sentence of the intro should be something every reader already knows. Give them an anchor first."
- mapping: R-709
- overlaps: [R-212]

## C-710 — Information-flow revision check
- trigger: "User is doing a revision pass and wants a mechanical procedure for old-before-new."
- example_comment: "Underline every piece of new information in each sentence. Then check: does each sentence begin with a backwards link?"
- mapping: R-710
- overlaps: [R-213]
- note: "Diagnostic procedure, not a single-sentence comment — invoke when user asks for a revision technique."

## C-711 — Passive voice where active would be clearer
- trigger: "The actor matters and is obscured by this passive clause."
- example_comment: "Which team or instrument performed this step?"
- mapping: R-711
- overlaps: [R-214]
- cultural_note: "US-scientist preference; UK usage is more permissive of passive (Greg's framing)."

## C-712 — Passive voice obscures agency
- trigger: "The actor matters and is obscured by this passive clause."
- example_comment: "Which team or instrument performed this step?"
- mapping: R-712
- overlaps: [R-215, R-216]
- exceptions: [politeness, speculation, object_more_important_than_subject]

## C-713 — Too many 'we' in a paragraph
- trigger: "Author-centered sentences obscure the finding or lose the paragraph's topic."
- example_comment: "Which finding should the reader follow? Make it the subject here."
- mapping: R-713
- overlaps: [R-217, R-218]
- diagnostic: "Check whether repeated subjects obscure the result."

## C-714 — Needless words / hedging stack
- trigger: "Excessive hedging (may possibly, might possibly) or ineffectual filler that adds no information."
- example_comment: "Cut it. Does this word do work? If not, delete."
- mapping: R-714
- overlaps: [R-221, R-225, R-229, R-230]
- source_attribution: "Duke sciwriting Lesson 3."

## C-715 — Specific filler phrase present
- trigger: "A phrase repeats information without clarifying the sentence."
- example_comment: "The sentence already makes this point. Trim the preface."
- mapping: R-715
- overlaps: [R-222]
- note: "Preserve meaningful pairings."

## C-716 — Paragraph boundaries don't match
- trigger: "Last sentence of one paragraph does not connect to the first sentence of the next; or first and last sentences of a paragraph contradict."
- example_comment: "First and last sentences of the paragraph should match. So should the seams between paragraphs."
- mapping: R-716
- overlaps: [R-231]

## C-717 — Sentence-construction priority violated
- trigger: "Sentence is incomplete, run-on, needlessly complex, unjustified, or has a wide subject-verb gap."
- example_comment: "Priorities: complete, non-run-on, simple, justified, subject near verb. Which one is this sentence failing?"
- mapping: R-717
- note: "class7b-specific (p20). Distinct from class7 R-245's clarity/accuracy/concision/flow/elegance list — both apply; agent may invoke either depending on the failure mode."

## C-718 — Plagiarism (text-level)
- trigger: "Sentence, phrase, or passage too close to a published source without attribution."
- example_comment: "Too close to the source. Rewrite from scratch in your own voice, then cite."
- mapping: R-718
- overlaps: [R-246]
- canonical_reference: "https://owl.purdue.edu/owl/avoiding_plagiarism/index.html"
- note: "Ethics rule. Greg frames this as career-ending: 'Our careers are built off of our reputations, which depend on our integrity.'"

## C-719 — LLM-mediated plagiarism risk
- trigger: "Passage known to be LLM-generated has not been edited or checked against a plagiarism detector."
- example_comment: "If this sentence came from an LLM, you own it. Edit it. Check it. Cite the underlying source."
- mapping: R-719
- severity_note: "Career-threatening. Journal plagiarism software is not guaranteed to catch LLM-mediated plagiarism (false negatives AND false positives both risks)."

## C-720 — Figure/title plagiarism (close imitation)
- trigger: "Figure closely resembles a prior published figure without attribution; paper title suspiciously close to a prior paper on the same dataset; analysis of proprietary data submitted without attribution to the program PI."
- example_comment: "These plots are too close to {prior_source}. Either cite and attribute explicitly, or regenerate from scratch."
- mapping: R-720
- note: "Don't come close to the line. Plagiarism extends beyond text to plots, figures, and titles."
