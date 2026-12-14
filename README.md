# Astro Writing

[中文说明](#中文说明)

An editing skill for astronomy papers and observing proposals. It helps authors follow an argument from the research question to the evidence, then refine the prose. It works with LaTeX, Markdown and pasted text in Codex and Claude Code.

Astro Writing is based on **Greg Herczeg’s [Advanced Writing for Astronomy](https://gherczeg.github.io/writingcourse/)** at Peking University. This project adapts his course principles into editorial questions and example comments and is shared with his permission.

## Features

- **Review the argument** across a manuscript or within a single section. Check whether the discussion answers the research question and whether the results support the conclusions.
- **Clarify methods and results** by flagging missing steps, ambiguous sample definitions, unclear comparisons and unexplained non-detections.
- **Review observing proposals** for a clear connection between the science goal, the measurements needed and the requested telescope time.
- **Get bilingual feedback** with short English comments tied to specific passages and Chinese explanations of why each change matters.
- **Polish the language** while preserving the author’s voice, technical terms and degree of scientific certainty.
- **Edit files directly or preview revisions.** Choose a section or the full manuscript. The skill summarizes changes and flags unresolved scientific questions for the author.

## Install

Choose the command for your assistant. Run it in a terminal, then start a new session.

**Codex**

```sh
git clone https://github.com/cetizhao/astro-writing.git "$HOME/.agents/skills/astro-writing"
```

**Claude Code**

```sh
git clone https://github.com/cetizhao/astro-writing.git "$HOME/.claude/skills/astro-writing"
```

You can also [download the ZIP](https://github.com/cetizhao/astro-writing/archive/refs/heads/main.zip), extract it and rename the extracted folder to `astro-writing`. Put it in the appropriate skills directory above. Keep [SKILL.md](SKILL.md) and [corpus/](corpus/) together at the top of the folder.

## Use

In Codex, start your request with `$astro-writing`. In Claude Code, use `/astro-writing`. You can describe the task in ordinary language or use the options below.

| Task | Example in Codex |
| --- | --- |
| Review the abstract | `$astro-writing main.tex abstract` |
| Check whether the discussion answers the introduction | `$astro-writing --whole main.tex` |
| Include optional course preferences | `$astro-writing --mode strict main.tex 3` |
| Edit the wording of one subsection | `$astro-writing --edit --mode polish main.tex 3.2` |
| Revise the full manuscript | `$astro-writing --edit main.tex` |
| Review the technical justification of a proposal | `$astro-writing --as proposal proposal.md` |

**Feedback is read-only by default.** Comments pair a short English question or edit with a Chinese explanation. Ask for English only or another language if you prefer.

**Direct editing writes to your files.** Use `--edit` or explicitly ask for a revision. A section number limits the changes to that section, including its source file in a split LaTeX project. Ask for a preview or a separate copy to keep your original untouched. Pasted text is revised in the reply.

The default mode prioritizes the argument, the evidence and the reader’s understanding. `--mode strict` adds course preferences and identifies them separately. `--mode polish` keeps the structure and focuses on language. Review suggested changes for scientific accuracy before submission.

## Sources

The skill consults relevant entries from [615 writing notes](corpus/rules/) and [365 example comments](corpus/comments_corpus/). The notes include source references and exceptions. The example comments are editorial adaptations.

| Source | Contents |
| --- | --- |
| `slides` | 336 notes on paper structure, figures, language and observing proposals |
| `lectures` | 188 notes from classroom explanations and editing examples |
| `reference` | 91 language notes based on Shuang-Nan Zhang and Yun Xu, [arXiv:1011.5973](https://arxiv.org/abs/1011.5973) |

The default uses the course slides and lectures. Use `--source reference` for Zhang & Xu, `--source slides,reference` for a combination or `--source all` to include every source. The [writing principles](corpus/philosophy.md) explain the approach.

## 中文说明

Astro Writing 是一个用于审阅和修改英文天文学论文、观测申请书的技能。它基于 Greg Herczeg 的《Advanced Writing for Astronomy》课程整理，经他许可分享。

按上面的安装说明选择 Codex 或 Claude Code，安装后新开对话即可使用。

- **审阅**　`$astro-writing 请审阅 main.tex 第三节，重点看证据是否支持结论。`
- **直接改稿**　`$astro-writing 请直接修改 main.tex 的摘要，保留科学含义和不确定性。`
- **只看修改预览**　`$astro-writing 请润色第三节，在回复中给出修改稿，保留原文件。`

在 Claude Code 中把开头换成 `/astro-writing`。默认审阅提供英文批注和中文解释。明确要求直接修改时，技能会写回指定文件，并说明改动。遇到样本范围、数据或科学解释不明确的地方，会保留原文并提出问题。已有清晰表达可以原样保留。
