---
title: Write in the active voice and address the reader
impact: HIGH
tags: [voice, tense, steps]
---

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
