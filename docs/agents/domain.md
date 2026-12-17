# Domain docs

## Before exploring, read

- `GLOSSARY.md`: use its terms in issues, docs, commits, and code. When a concept you need has no term, propose one.
- `docs/rfcs/`: read each front matter, then open the accepted and postponed RFCs that touch your area.
- `docs/adr/`: open the ADRs whose `paths` cover the files you will change.

When a file or folder does not exist yet, proceed without it.

## Record a decision

- What the repo or the workflow does: open an issue. When the discussion needs a written proposal, copy `docs/rfcs/0000-template.md` to the next free number, and set `issue` to the discussion.
- How something is built: write an ADR when the decision is hard to reverse, surprising without context, and the result of a real trade-off. Copy `docs/adr/0000-template.md` to the next free number.
- Replacing an ADR: mark the old one `superseded` with `superseded-by`, and set `supersedes` in the new one.

## Flag conflicts

When your work contradicts an accepted RFC or ADR, name it and say why it is worth reopening.
