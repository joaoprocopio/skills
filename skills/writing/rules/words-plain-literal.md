---
title: Use plain, literal, exact words
impact: HIGH
tags: [word-choice, filler, precision]
---

The codebase is the word list. Write the real symbol, file, flag, or command, not a description of it. Everywhere else, pick the word a developer says out loud: `use`, `help`, `do`, `about`, and `if`. A long word earns its length only with precision.

- Name the literal thing in place of a metaphor: `base` for "substrate", `goal` for "north star", `add` for "wedge in". For "surface", "primitive", or "harness", write the concrete thing the word stands for.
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
