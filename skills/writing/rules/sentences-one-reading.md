---
title: Write sentences that parse one way
impact: HIGH
tags: [ambiguity, consistency, translation]
---

A sentence that needs a second read hides its subject, its action, or its consequence. Name all three.

- Give each thing one name and each word one meaning, everywhere. "The gate", "the ratchet", and "the budget check" for one thing teach the reader three things.
- Point every `it`, `they`, and `this` at one obvious noun, and repeat the noun when in doubt.
- Place `only` and `not` next to the word they change: "only fails on growth" and "fails only on growth" differ.
- Turn a noun string into a clause: "the proto import budget check script" becomes "the script that checks the proto-import budget".
- Keep the small words: articles, `that`, and the verb of every clause.
- Write `a, b, or both` in place of `a/b` or `and/or`, and `for example` and `that is` in place of Latin abbreviations.
- Write `it is` and `you will` in full, and plain phrasing in place of idioms.

**Incorrect:**

```md
Phase 1 moves the converters and Phase 2 the runtime, which breaks the build.
```

**Correct:**

```md
Phase 1 moves the converters. Phase 2 moves the runtime, and that move breaks the build.
```
