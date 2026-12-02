---
name: writing
description: Principles for clear technical prose in any container, such as docs, READMEs, reports, PR bodies, commit messages, and code comments. Use when drafting, editing, or reviewing prose that a person or an agent will read.
---

# Writing

Good technical prose gives a busy reader the point on the first read. Every sentence parses one way, names the real thing, and earns its place. Four principles drive every rule below them.

## Principles

1. **The reader decides.** Know who reads the text and what they do next: configure, decide, debug, or merge. Every choice serves that job. When a rule makes a sentence worse, rewrite the sentence until it obeys the rule and reads naturally.
2. **The point comes first.** A reader who stops after the first sentence still leaves with the conclusion.
3. **Specific beats general.** A number, a name, or an example beats a category. A sentence that could appear unchanged in another project's docs says nothing about this one.
4. **Each sentence reads one way.** A tired engineer, a non-native reader, a translator, and an agent all parse it the same way on the first read.

## Containers

Sentence-level rules apply in every container. Page-level rules (tone, headings, lists, code blocks, and source layout) fit each container this way:

- **Code comment or docstring**: one idea, present tense, the why over the what.
- **Commit message**: an imperative subject line, then a body that says why the change exists and what it trades off.
- **PR body**: what changed and why in the first paragraph, then what to review as a list. Link logs and tables rather than paste them.
- **README, report, or page**: every rule applies.

## Rules

Ordered by impact. Read a rule file before you work in its area.

| Rule                                                          | Read when                                                                |
| ------------------------------------------------------------- | ------------------------------------------------------------------------ |
| [reader-lead-with-point](rules/reader-lead-with-point.md)     | ordering paragraphs, choosing details, or explaining a decision          |
| [voice-active-direct](rules/voice-active-direct.md)           | choosing voice, tense, or person, or writing steps                       |
| [words-plain-literal](rules/words-plain-literal.md)           | picking a word, naming a thing, or qualifying a claim                    |
| [sentences-one-reading](rules/sentences-one-reading.md)       | a sentence needs a second read, or one thing has two names               |
| [ai-tells](rules/ai-tells.md)                                 | prose sounds generated, polished, or generic                             |
| [tone-by-doc-kind](rules/tone-by-doc-kind.md)                 | starting a document, or a document mixes tutorial, how-to, and reference |
| [structure-headings-lists](rules/structure-headings-lists.md) | writing headings, section openings, or lists                             |
| [format-literals](rules/format-literals.md)                   | adding code blocks, placeholders, units, emphasis, or links              |
| [punctuation-ascii](rules/punctuation-ascii.md)               | punctuating, or laying out Markdown source                               |
