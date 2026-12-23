---
name: writing
description: Steps and rules for clear technical prose in any container, such as docs, READMEs, reports, PR bodies, commit messages, and code comments. Use when drafting, editing, or reviewing prose that a person or an agent will read.
---

# Writing

Good technical prose gives a busy reader the point on the first read. Every sentence parses one way, names the real thing, and earns its place.

To write or edit, take the steps in order. A commit message or a code comment skips [Find the home](#2-find-the-home) and [Order the ideas](#3-order-the-ideas). To review, take every step except the draft, leave the text as it is, and report each finding as the line, the rule it breaks, and a rewrite.

## 1. Name the reader

Say who reads the text and what they do next: configure, decide, debug, or merge. Every later choice serves that job.

For a page, pick one kind too, because the kind sets the tone:

- **Tutorial** (the reader learns by doing): warm and predictable. Open with what the reader will build, and show the expected output after every step.
- **How-to** (the reader is mid-task): terse. The title names the task ("Rotate the signing key"). Assume competence, link background, and allow forks ("If you want x, do y.").
- **Reference** (the reader looks up a fact): neutral and exhaustive. Mirror the structure of the thing it describes, state facts and limits, and generate it from code where possible.
- **Conceptual** (the reader wants to understand): one bounded topic, explained so the reader could teach it back. Trade-offs, history, and opinion belong here.
- **Troubleshooting** (something broke): acknowledge, then fix.

A page does one job. When content drifts into another kind, split it and link the two.

Done when one sentence names the reader, their next action, and the kind of page.

## 2. Find the home

When several maintained pages state one fact, a change updates some of them and leaves the rest wrong. Give each fact one home, the page whose job is to state it, and have every other page link there with at most one line of summary.

Search the repo for each fact you plan to write. When a page already states it, link to that page. When two pages state it, link to the better home and tell the user about the copy.

A PR body or a dated report skips this step. It records one moment and stands alone, so it repeats the facts its reader needs.

Done when each fact in your plan is either new to the repo or a link.

## 3. Order the ideas

List the concepts the text relies on, and note which ones the reader brings. Put the explanation of every other concept before the first passage that relies on it, and define a coined term there. When no order avoids an early mention, keep that mention to the name and a link.

The conclusion still opens the text. State it in words the reader already knows, and let the explanation follow.

Done when no passage relies on a concept that a later one explains.

## 4. Draft

Put the conclusion first, then the reasons, then the detail, so a reader who stops after the first sentence still leaves with the point. Put the common case before the exceptions. Say why, because the reason is the part the reader cannot infer from the code.

**Incorrect** (the reader digs for the point):

```md
We looked at several options for caching, including Redis and an in-memory LRU, and after some benchmarking we found trade-offs, so we went with the LRU.
```

**Correct:**

```md
We cache in an in-memory LRU. Redis added 4 ms per request, and the cache fits in 64 MB.
```

Fit the text to its container:

- **Code comment or docstring**: one idea, present tense, the why over the what.
- **Commit message**: an imperative subject line, then a body that says why the change exists and what it trades off.
- **PR body**: what changed and why in the first paragraph, then what to review as a list. Link logs and tables rather than paste them.
- **README, report, or page**: open the document, and each major section, with a summary of what it covers.

Done when the opening states the point and each paragraph holds one idea in two to four sentences.

## 5. Prove

Check every example that the reader will copy against the current source. Run it, compile it, or take it from a file that the repo already tests. An example that would change a real system counts as one you could not check. When an example shows only the lines that make the point, check the complete version and link to it.

Check that a file count or directory tree in the text matches the repo, and give the command that regenerates it.

Done when each example has passed, or you have told the user that you could not check it and why.

## 6. Cut

Check every sentence against the [sentence rules](#sentence-rules). Check a README, report, or page against the [page rules](#page-rules) too. Rewrite what fails:

- Delete a sentence that could appear unchanged in another project's docs.
- Delete a number, name, or detail when a more general phrasing leaves the reader's next action unchanged.
- When a rule makes a sentence worse, rewrite the sentence until it obeys the rule and reads naturally.

Done when every sentence, the rewritten ones included, has passed every rule that applies to it.

## Sentence rules

### Voice

Name the actor and give it the verb: "the compiler validates queries". If a sentence still parses after you append "by monkeys", it is passive, so rewrite it. Keep the passive only when the actor is unknown or beside the point.

- Address the reader as `you`. Use `we` for a deliberate choice by the authors ("we deprecated v1") and for steps a tutorial takes together.
- Write steps in the imperative, one instruction per sentence: "Click **Add Project**".
- Put the condition or the risk before the instruction: "To delete the project, click **Delete**."
- Use the present tense for what ships today, and `will` only for behaviour that happens later.
- Write whole sentences in paragraphs, with their articles and verbs. Fragments belong in list items.
- Aim for 20 words a sentence and vary the length below it. Split a sentence that holds two ideas.

**Incorrect:**

```md
The config file should be edited by the user. Parser rejects bad date -> exit 2.
```

**Correct:**

```md
Edit the config file. The parser rejects a bad date and exits with code 2.
```

### Words

The codebase is the word list. Write the real symbol, file, flag, or command, not a description of it. Everywhere else, pick the word a developer says out loud: `use`, `help`, `do`, `about`, and `if`. A long word earns its length only with precision, and a number, a name, or an example beats a category.

- Name the literal thing in place of a metaphor or an idiom: `base` for "substrate", `goal` for "north star", `add` for "wedge in". For "surface", "primitive", or "harness", write the concrete thing the word stands for.
- Name the mechanism, not the feeling: "types that follow your schema" becomes "a column rename fails the build".
- Replace a vague qualifier with the fact: "significantly faster" becomes "200 ms faster", and "most requests" becomes "99.4% of requests".
- Replace `easy`, `simple`, and `quick` with the fact behind them: "one command", "default settings".
- State a claim with one qualifier at most, and name the source behind "experts believe".
- Drop filler: "in order to" becomes "to", and `very`, `just`, `really`, and `simply` go.
- Write `-ing` words only as the name of a thing ("the heading"): "When you are doing this" becomes "When you do this".

**Incorrect:**

```md
The new pipeline leverages caching to significantly enhance build times.
```

**Correct:**

```md
The pipeline caches `node_modules`, so a build takes 40s instead of 3 minutes.
```

### One reading

A tired engineer, a non-native reader, a translator, and an agent all parse the sentence the same way on the first read. A sentence that needs a second read hides its subject, its action, or its consequence, so name all three.

- Give each thing one name and each word one meaning, everywhere. "The gate", "the ratchet", and "the budget check" for one thing teach the reader three things.
- Point every `it`, `they`, and `this` at one obvious noun, and repeat the noun when in doubt.
- Place `only` and `not` next to the word they change: "only fails on growth" and "fails only on growth" differ.
- Turn a noun string into a clause: "the proto import budget check script" becomes "the script that checks the proto-import budget".
- Keep the small words: articles, `that`, and the verb of every clause.
- Write `a, b, or both` in place of `a/b` or `and/or`, and `for example` and `that is` in place of Latin abbreviations.
- Write `it is` and `you will` in full.

**Incorrect:**

```md
Phase 1 moves the converters and Phase 2 the runtime, which breaks the build.
```

**Correct:**

```md
Phase 1 moves the converters. Phase 2 moves the runtime, and that move breaks the build.
```

### Generated prose

Generated prose has a recognisable shape, and a reader who spots it stops trusting the content. Each pattern has a direct replacement:

- **Recap transitions** ("Now that we've explored..."): pivot straight to the next point ("In practice...", "The catch is...").
- **Stop-start fragments** ("This was manual. Now it's automatic."): join one idea into one sentence.
- **Spec-sheet voice** (`provides`, `is configurable`): say what the reader does with it.
- **Personified machines** ("hand the browser a URL"): give the action to its real actor ("the browser fetches the URL").
- **Aphorisms and slogans** ("wire it or delete it"): say the literal thing.
- **Rhetorical questions** ("Why does this matter?"): state the answer.
- **`-ing` tails** ("..., ensuring reliability"): state the fact or cut the tail.
- **"Not just X, but Y"** and **forced triads**: state the point, with the natural number of items.
- **False ranges** ("from startups to enterprises"): list the items.
- **AI vocabulary** (`crucial`, `delve`, `enhance`, `foster`, `pivotal`, `showcase`, `underscore`, `landscape`): use the plain word.
- **Generic endings** ("The future looks bright."): end on a specific plan or fact.

### Punctuation

Periods and commas set the rhythm. When a thought needs separation, end the sentence.

- Write straight quotes, three periods for an ellipsis, and words in place of arrows.
- Use the serial comma: "a, b, and c".
- Use a colon to introduce a list, an example, or a list item's description.
- Turn semicolons and dashes between clauses into periods or commas.
- Reserve `&` for constrained space, such as buttons and nav labels.

## Page rules

### Headings

A reader navigates by headings, so each one says what its section holds:

- Sentence case at every level, one `h1`, and levels that descend one step at a time.
- A verb phrase for a task ("Configure environment variables"), and a noun phrase for a concept.
- The reader's question in place of the feature's internal name, and a specific phrase in place of "Overview" or "Notes".

Spell out an acronym on first use.

### Lists

Turn three or more parallel items into a list: numbered for a sequence, bulleted otherwise. A full sentence that ends in a colon introduces the list, unless the list is the whole section. The items share one grammatical form, and end with a period only when they are full sentences. A definition item reads `- **Term**: description`. When the description only restates its label, write the item as prose.

### Code, units, and links

The reader copies code and placeholders, so make them correct and obvious:

- Give every code block a language tag. Keep it under 80 columns and 25 lines, omit defaults, and let the prose explain it.
- Write text placeholders in descriptive `snake_case` (`your_access_token_here`), so a double-click selects all of it, and number placeholders that count up (`1234567890`).
- Write units after a space in uppercase (`64 KB`, `200 ms`), and seconds bare (`30s`).
- Put paths, identifiers, extensions, and short snippets in `inline code`.
- Use **bold** for a UI element or a critical fact. Bold that only adds tone signals a weak sentence, so rewrite the sentence.
- Make link text name the destination ("the [config reference](...)").

### Markdown source

Write one paragraph per line and let the editor wrap it. Put one blank line before a heading and around a code block, and let headings, not horizontal rules, separate sections.

## Sources

Find the home, Order the ideas, and Prove adapt ideas from Matt Pocock's [perfect-docs](https://github.com/mattpocock/skills/tree/main/skills/in-progress/perfect-docs), a skill for the documentation site of a library.
