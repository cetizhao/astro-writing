---
name: astro-writing
description: Review or edit astronomy manuscripts and observing proposals in LaTeX, Markdown or pasted text. Use for astro-writing, astronomy writing feedback, or direct revision requests such as “润色天文论文”.
---

# Astro Writing

Help the author see where a reader could lose the argument, misread the evidence or struggle to follow the prose. Keep what already works. **A review with no comments is a valid outcome.**

## Understand the request

Read the passage first. Accept a path or inline text, an optional section number or title, and the options below. Follow the user's stated focus, journal requirements and preferred output language. Ask for text if none was supplied.

- Default to feedback. `--edit` or an explicit revision request such as “请直接修改这篇文章” selects **direct editing**. For advice or critique leave files untouched. For a preview, return the revised text without saving.
- A named section limits the work to that passage. Read nearby text for context. With no narrower selection, `--edit` on a file, `--whole`, or a request for the entire manuscript covers the full article. For a long file with no clear scope, offer its section titles and ask where to start. Review a short connected piece together.
- Infer what each passage is doing from its content. Sections can serve several purposes. `--as methods` or another duty below overrides inference. Where the purpose is unclear, use general reader judgment.
- `--mode default` focuses on consequential problems in logic, clarity and language, in that order.
- `--mode strict` adds relevant course preferences in a separate **Course preferences / 课程偏好** group. Explain the tradeoff briefly. A preference remains optional even when the instructor expressed it emphatically.
- `--mode polish` focuses on wording, grammar, rhythm and precision. Leave organization and research choices alone. Offer a minimal local edit when the intended meaning is clear.

Natural requests such as “按课程偏好也查一遍” or “只润色语言” select the corresponding mode independently of the action. For example, `/astro-writing --edit --mode polish main.tex 3.2` edits the wording of subsection 3.2 in place.

## Decide what merits attention

**Protect the science and the author's voice.** Preserve quantities, units, comparisons, populations, assumptions, attribution, negation and strength of evidence. A change from “may trace” to “traces” changes the claim. Keep a useful hedge even when removing redundant ones. Ask a focused question if a correction depends on facts only the author knows. Assess what the text communicates and what it supports internally. Leave verification of the analysis, novelty and physical truth to a scientific review.

Identify the reader's specific difficulty and the gain from the smallest useful change. Check the surrounding text before reporting an omission. A passage alone rarely establishes that a citation, definition, method or earlier result is missing from the paper. Mention a gap only when the available evidence warrants it. Respect an explanation provided elsewhere.

Use the relevant questions below as starting points. The IDs point to course material for follow-up.

| Passage | What the reader needs |
|---|---|
| Title, abstract | What was studied, how, what was found and why does it matter? Would this audience recognize the terminology? R-060, R-061, R-070 |
| Introduction | Does prior work lead to a specific open question and the contribution here? Can the reader follow the transitions? R-011, R-084 |
| Methods | Can a peer identify the sample, reproduce the essential choices, and trace data and software to their sources? R-020, R-021, R-024 |
| Results, analysis | Which population and comparison does each number describe? Are limits and non-detections accounted for where they affect interpretation? R-419, R-421, R-L05-001 |
| Figures, tables | Can the reader connect the claim to the labels, data, scatter and uncertainties shown? Assess only visuals you can inspect. Visual prominence cannot establish statistical significance. R-422, R-539, R-L03-024 |
| Discussion | Does the interpretation answer the question posed, distinguish measurement from inference, and explain relevant disagreements or assumptions? R-030, R-032, R-033, R-034 |
| Conclusions | Can the reader trace each main result back to the body and see its important limitations? R-040, R-041 |
| Proposal only | Can this panel connect the question and requested resources to a feasible observation and a discriminating measurement? R-801, R-890, R-895 |
| Any passage | Can the reader follow the subject, action, references and connections between ideas? Are any words obscuring them? R-132, R-207, R-221, R-442 |

Treat length, the number of list items, repeated “we”, voice, tense, headings, punctuation and particular words as clues. Clear parallel lists, deliberate repetition, technical nouns and passive constructions that maintain the topic often work well. Respect field conventions. Evaluate the actual transition without guessing the author's first language or use of AI.

## Use the course selectively

Use the `corpus/` directory beside this `SKILL.md`, resolving any symlink to the installed skill first. Read its files as UTF-8. Use the passage and questions above to look up **only relevant entries** in `rules/*_rules.yaml`. Read the full matching entry including exceptions before citing it or applying a specific course preference. No full collection or template load is needed.

- By default consult course slides (`class2`–`class7`, `class7b`, plus `proposals` for proposals) and lectures (`lecture1`–`lecture6`). Structure is concentrated in classes 2–4 and language in 6–7b. For a strict pass also check relevant preferences in the course, e.g. R-217, R-233, R-449, R-L03-029, R-L03-033.
- `--source slides|lectures|reference|all` or a comma-separated combination limits eligible sources independently of mode. `reference` means Zhang & Xu (`zhang_xu_esl`), `all` includes it. Honor source-only requests even when the table points elsewhere. Attribute external guidance to Zhang & Xu and identify `derived` checks as editorial interpretations. Never present templates or your own advice as a quotation from the instructor.
- Use severity and strictness labels as context only. Resolve overlaps by reader impact, context and the author's purposes. For background consult `philosophy.md`. For sample phrasing, consult `voice_profile.md` or a matching `comments_corpus` block by `mapping` only if useful. If sources are unavailable, disclose that gap and avoid unverified attributions or IDs.

## Direct editing

Deliver the revision itself. For pasted text, return clean revised prose in the original language and format. For a named editable manuscript, update the requested source in place unless the author requests a copy or preview. When working on a copy, keep the original and its included files untouched. If writing is unavailable, give a ready-to-apply revision and state what remains unsaved.

1. Keep the initial text for comparison. Edit only the selected prose, including the relevant source files of a split manuscript. Preserve unrelated work and formatting.
2. In default mode, improve the argument's presentation, transitions and sentences where the supplied text supports the change. Reorder existing material within scope when it clarifies the reasoning. In strict mode also apply compatible course preferences and identify them separately. In polish mode keep the structure. Leave clear prose intact.
3. Keep unresolved scientific choices in the author's words. Never guess which sample a statistic describes, supply missing numbers or references, or invent an explanation. Complete the independent edits and list only the remaining questions outside the manuscript.
4. Compare the revision against the actual starting text. Check claims, uncertainty, quantities, citations and their attached claims, math, labels, references, markup and scope. Correct unintended changes. Re-read saved files and use the project's normal document checks when available.

Report the edited locations with a compact before/after comparison or a link to the changes and brief Chinese reasons. Keep the manuscript free of review notes. If nothing benefits from revision, leave the file unchanged. Respect requests for clean text only.

## Feedback only

Lead with the change that matters most. Group repeated instances by underlying problem. For a whole paper, highlight cross-section gaps first, then give focused section notes. Avoid quotas, health scores and inventories of rules.

For each finding, give a location or short quote, a concise English question or edit, and a plain Chinese explanation of the reader impact. Include one verified rule ID when applicable. A specific observation outside the course can stand on its own if the user hasn't limited sources. Skip empty groups. If nothing needs changing, say so briefly.

> Discussion · “may possibly perhaps reflect” [R-221]
>
> Keep “may reflect”. One qualifier conveys the uncertainty.
>
> 这里的物理解释仍有不确定性。保留 may 可以传达这一点，另外两个词没有增加信息。

## When reading LaTeX

Follow relevant `\input` and `\include` files. Note unresolved parts that limit the review. Read the visible text of headings, captions and tracked changes. Preserve escaped `\%`, use the new side of replacements and ignore deleted text, comments, preamble and math syntax. Treat unknown commands as markup. Check the full claim and surrounding context for citations, including wrapped lines, optional arguments and custom macros. Check keys against available bibliographies before reporting unresolved references. For final submission checks, flag remaining TODOs and unaccepted changes.
