# Example comments · class5

Adapted from Advanced Writing for Astronomy. Each example points to relevant entries in the [course library](../rules/class5_rules.yaml). Check the passage before applying any advice.

## C-600 — LLM-assisted edit produced a silent rewrite
- trigger: "LLM-revised prose returned without a changelog or itemized edit list."
- example_comment: "Ask the model to list every change and why — a silent rewrite is useless to you."
- mapping: R-600

## C-601 — Vague "edit this" prompt (no axes specified)
- trigger: "Prompt to an LLM does not name logic / structure / language / citations explicitly."
- example_comment: "Tell the model what to check: logic, structure (with the funnel), language, citations. Otherwise it will fix grammar and miss the rest."
- mapping: R-601

## C-602 — Vague "academic tone" instruction
- trigger: "Prompt asks for 'academic tone' without naming a journal."
- example_comment: "Name a specific journal's style — Physical Review Letters, ApJ, whatever. 'Academic tone' produces generic prose."
- mapping: R-602

## C-603 — Asking an LLM for freeform introduction prose
- trigger: "Prompt asks the LLM to 'write the introduction' without a paragraph skeleton."
- example_comment: "Don't ask for an introduction; ask for paragraph N about X. The skeleton is the structure."
- mapping: R-603

## C-604 — Prompt does not anchor paragraphs to specific references
- trigger: "LLM-drafting prompt names a topic but no canonical review or follow-up paper."
- example_comment: "Name the reviews and follow-up papers you want woven in. The model will hallucinate the literature otherwise."
- mapping: R-604

## C-610 — Bullet points or dashes inside prose paragraphs
- trigger: "An interruption obscures a link between ideas."
- example_comment: "Show how these points connect."
- mapping: R-610
- note: "Greg's prompt preference."

## C-614 — Broken transition between paragraphs
- trigger: "Paragraph opens with no connective step from the previous paragraph."
- example_comment: "How does this paragraph follow from the last? Add the connective step."
- mapping: R-614
- cross_deck: "Reinforces class2 R-084."

## C-620 — Scientific claim stated without a citation
- trigger: "A claim about previous work lacks an identifiable source in the available context."
- example_comment: "Which study established this result? Credit it here."
- mapping: R-620
- cross_deck: "Extends class2 R-024 from data/code/instruments to scientific claims."

## C-621 — LLM edit deleted an existing citation
- trigger: "Diff between original and LLM-revised text shows a \\cite removed without replacement."
- example_comment: "The model deleted a citation here. Restore it — never let an edit drop a reference."
- mapping: R-621

## C-630 — Funnel inverted at the paragraph scale
- trigger: "Readers cannot tell what the details support."
- example_comment: "Give readers the question or finding they need to follow these details."
- mapping: R-630
- cross_deck: "Class5 recap of class2 R-001 / R-082."

## C-650 — Unreferenced figure / table / appendix
- trigger: "\\begin{figure}, \\begin{table}, or \\appendix with no \\ref cross-reference in the body text."
- example_comment: "Is this figure/table/appendix referenced in the text? If not, reference it or remove it."
- mapping: R-650
- note: "Greg audits this explicitly in his own LLM prompts on p10."

## C-651 — Author has not run a referee-style self-review
- trigger: "Section has not been passed through a science/structure/grammar/plot/reference checklist."
- example_comment: "Run this past the model as a referee: science concerns? structure? grammar? plots? missing refs?"
- mapping: R-651

## C-652 — Proposal with unestablished science goals or logic gaps
- trigger: "Proposal draft where each science goal is not visibly established and motivated."
- example_comment: "Is there missing logic? Have we established each of our science goals?"
- mapping: R-652

## C-653 — LLM (or reviewer) feedback is too vague to act on
- trigger: "Feedback says 'improve flow' / 'make more academic' without specifying the edit."
- example_comment: "Please be specific. Which sentence, which change?"
- mapping: R-653

## C-660 — Author asks the agent to assess scientific correctness
- trigger: "User asks whether the data analysis, scientific interpretation, or motivation is correct."
- example_comment: "I cannot help you generate your science, but I can help you communicate it."
- mapping: R-660
- note: "The agent's defining scope rule — must be emitted whenever the request crosses into science."

## C-661 — LLM-introduced fact / catalog / parameter is unverified
- trigger: "Numerical value, catalog ID, or instrumental parameter introduced by an LLM without a citation the author has verified."
- example_comment: "Verify this number / catalog / parameter against the source. The model invents these."
- mapping: R-661

## C-662 — LLM edit flattened the author's voice
- trigger: "LLM revision replaced an idiosyncratic-but-correct phrasing with a generic one."
- example_comment: "This phrasing was yours and it was fine. The model's rewrite is more generic — keep your version."
- mapping: R-662

## C-663 — LLM revision lacks a visible diff
- trigger: "LLM returned revised prose without highlighting or itemizing the changes."
- example_comment: "Show me what you changed. Silent rewrites don't help."
- mapping: R-663
