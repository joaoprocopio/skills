---
title: Format code, placeholders, units, and links consistently
impact: LOW
tags: [code-blocks, placeholders, links, emphasis]
---

The reader copies code and placeholders, so make them correct and obvious:

- Give every code block a language tag. Keep it under 80 columns and 25 lines, omit defaults, and let the prose explain it.
- Write text placeholders in descriptive `snake_case` (`your_access_token_here`), so a double-click selects all of it, and number placeholders that count up (`1234567890`).
- Write units after a space in uppercase (`64 KB`, `200 ms`), and seconds bare (`30s`).
- Put paths, identifiers, extensions, and short snippets in `inline code`.
- Use **bold** for a UI element or a critical fact. Bold that only adds tone signals a weak sentence, so rewrite the sentence.
- Make link text name the destination ("the [config reference](...)"), and link the canonical page in place of restating it.
- Check that a file count or directory tree in the text matches the repo, and give the command that regenerates it.
