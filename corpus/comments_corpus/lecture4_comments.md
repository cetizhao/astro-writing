# Example comments · lecture4

Adapted from Advanced Writing for Astronomy. Each example points to relevant entries in the [course library](../rules/lecture4_rules.yaml). Check the passage before applying any advice.

## C-L04-001 — Nominalization
- trigger: "'performed an analysis', 'conducted an investigation', 'achieved an understanding' — verb dressed up as noun."
- example_comment: "Use the verb. 'We analyzed the data' beats 'We performed an analysis of the data'. Underline every nominalization in the manuscript and check each one."
- mapping: R-L04-001, R-L03-045
- note: "Don't auto-replace all of them — sometimes the noun is what you want. Eyeball each."

## C-L04-002 — Science not scientist as subject
- trigger: "Sentences where 'we' or 'the authors' is the subject of multiple consecutive sentences; passive constructions with no actor."
- example_comment: "Let the science be the subject, not the scientist. 'The bacteria move...' beats 'movement was accomplished by bacteria'."
- mapping: R-L04-004
- note: "Counter-balances active-voice rule — sometimes passive keeps the science as subject without 'we' overuse."

## C-L04-003 — Subject-verb distance too large
- trigger: "Subject and main verb separated by a clause or list long enough that the reader loses the connection."
- example_comment: "The subject and verb are too far apart — readers lose the thread. Move them together, or restructure with a numbered list."
- mapping: R-L04-007, R-L04-028
- note: "Underline subject and verb in each sentence as an editing pass."

## C-L04-004 — Sentence starts with new information
- trigger: "Sentence opening with an unfamiliar concept the reader hasn't been prepared for."
- example_comment: "Start with what the reader knows, end with the new idea. Right now the sentence opens cold — reader's brain races to unintended connections."
- mapping: R-L04-008, R-L03-013
- note: "Especially common after paragraphs that switch topics abruptly."

## C-L04-005 — First sentence of paper is too specific
- trigger: "Opening sentence of Introduction naming a specific object, instrument, or recent result without broader framing."
- example_comment: "The first sentence should be something all readers know — boring but anchoring. Right now it's too specific; widen the frame."
- mapping: R-L04-009, R-L03-042
- note: "Often the last sentence written (other than abstract)."

## C-L04-006 — Stacked hedges
- trigger: "'may possibly', 'might perhaps', 'could potentially' — multiple hedges in one clause."
- example_comment: "Pick one hedge. 'May possibly might' is three in one sentence — that's two too many."
- mapping: R-L04-014
- note: "Common in Discussion sections where authors are nervous about claims."

## C-L04-007 — Filler phrase
- trigger: "'note that', 'it should be noted that', 'it is important to realize', 'it's well known', 'so called'."
- example_comment: "Cut this phrase — it's a needless word signal. The reader can tell what's notable without being told."
- mapping: R-L04-015
- note: "Pairs with lecture2 R-L02-001 (LLM-style anti-patterns)."

## C-L04-008 — Overused 'respectively'
- trigger: "A long sequence makes the pairings hard to reconstruct."
- example_comment: "Put each value beside the quantity it describes."
- mapping: R-L04-016
- note: "Keep short clear pairings."

## C-L04-009 — Adverb inflation
- trigger: "'significantly larger', 'very important', 'highly uncertain', 'extremely reliable' — adverbs amplifying adjectives that already convey the meaning."
- example_comment: "Cut the adverb. 'Significantly larger' usually means just 'larger'. Use adverbs rarely."
- mapping: R-L04-017
- note: "Save adverbs for cases where the magnitude genuinely needs emphasis."

## C-L04-010 — Run-on sentence with multiple clauses
- trigger: "Sentence with 3+ clauses chained by 'and', 'which', 'where', relative clauses."
- example_comment: "Too many clauses — readers can't track. Split into 2–3 sentences, each with subject-verb-object. One clause per sentence."
- mapping: R-L04-018, R-L03-002
- note: "Greg's sentence-construction priority list (1, 2, 3)."

## C-L04-011 — 'Claimed' attribution
- trigger: "'X et al. claimed that...' when attributing a result."
- example_comment: "'Claimed' implies you don't believe them. If you agree, use 'reported' or 'found'. If you disagree, argue the case directly — don't hide behind word choice."
- mapping: R-L04-012
- note: "Same logic for similar distancing verbs ('suggested', 'asserted')."

## C-L04-012 — Paragraph transition mismatch
- trigger: "Last sentence of one paragraph and first sentence of next paragraph are about different topics with no bridge."
- example_comment: "The transition is abrupt — last sentence of previous paragraph should set up the first sentence of the next. Bridge them."
- mapping: R-L04-013, R-L03-010
- note: "Greg's preferred transition technique — inter-paragraph bridge."

## C-L04-013 — Subjects jump around within paragraph
- trigger: "Paragraph where consecutive sentences have unrelated subjects (e.g., 'The disk... The star... The planet... The disk...')."
- example_comment: "Subjects are jumping around — highlight each sentence's subject and check whether the structure matches what you're trying to convey. Sentences about one topic should be adjacent."
- mapping: R-L04-006, R-L04-032
- note: "Editing technique: literally highlight subjects."

## C-L04-014 — Repeated root word
- trigger: "Same root word repeated in one sentence ('growth... growth rate', 'observe... observation')."
- example_comment: "Repeated root signals awkward construction — find the real actor and make it the subject. 'The streaming instability increases growth' beats 'growth provides for increased growth rate'."
- mapping: R-L04-026
- note: "Diagnostic for missing-subject sentences."

## C-L04-015 — Two-clause observation sentence
- trigger: "'We observed X with Y and made measurements of Z' or similar two-verb observation reporting."
- example_comment: "Compress into one verb. 'We measured Z of X with Y' is shorter and clearer."
- mapping: R-L04-027
- note: "Common in Observations sections."

## C-L04-016 — 4+ item prose list with subject-verb gap
- trigger: "Long sentence enumerating 4+ assumptions, conditions, or properties as clauses, with the main verb far from the subject."
- example_comment: "The reader loses the main verb among these conditions. Move it forward or number the conditions."
- mapping: R-L04-028, R-L03-033
- note: "Reinforces lecture3 inline-list numbering rule."

## C-L04-017 — LLM-drafted text unchanged
- trigger: "Paper draft containing LLM-generated sentences that haven't been substantially rewritten."
- example_comment: "Change the words completely. LLM output may derive from other papers — you can plagiarize without realizing. Detection software isn't guaranteed to catch it. You're fully responsible for what you submit."
- mapping: R-L04-023, R-L04-021
- note: "Career-threatening if caught. Greg's LLM-plagiarism doctrine."

## C-L04-018 — Reproduced figure without attribution
- trigger: "Figure that reproduces or closely adapts another paper's plot, with no caption attribution."
- example_comment: "Credit the source in the caption and check reuse permissions."
- mapping: R-L04-024

## C-L04-019 — Anti-nominalization LLM auto-replace
- trigger: "Author used LLM to remove all nominalizations without eyeballing each change."
- example_comment: "Don't let the LLM auto-replace. My hit rate with LLM edits is about 50%. Use the LLM to surface candidates, then judge each one."
- mapping: R-L04-002
- note: "Applies to all LLM-assisted line editing."

## C-L04-020 — Editing only on screen
- trigger: "Author reports editing exclusively in Overleaf or another editor, without printing."
- example_comment: "Print the paper and edit with a red pen. Physical engagement forces focus. PDF form (vs source) helps catch more."
- mapping: R-L04-003
- note: "Workflow rule — easy to skip, but Greg is firm on it."
