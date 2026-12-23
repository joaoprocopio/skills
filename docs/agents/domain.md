# Domain docs

## Before exploring, read

- `GLOSSARY.md`: use its terms in issues, docs, commits, and code. When a concept you need has no term, propose one.
- `docs/rfcs/`: read the front matter of each `rfc.md`, then open the accepted and postponed RFCs that touch your area. Open a file in `research/` when you need the evidence behind an RFC.
- `docs/adr/`: read the front matter of each `adr.md`, then open the ADRs whose `paths` cover the files you will change.

When a file or folder does not exist yet, proceed without it.

## Record a decision

- What the repo or the workflow does: open an issue. When the discussion needs a written proposal, copy the `docs/rfcs/0000-template/` folder to the next free number, such as `docs/rfcs/0099-my-example-rfc/`, and set `issue` to the discussion.
- What you find out for an RFC: write one file per question in the `research/` folder of that RFC, and merge it through a pull request. The folder can hold research before `rfc.md` exists.
- How something is built: write an ADR when the decision is hard to reverse, surprising without context, and the result of a real trade-off. Copy the `docs/adr/0000-template/` folder to the next free number, so that the ADR is at a path such as `docs/adr/0099-my-example-decision/adr.md`.
- Replacing an ADR: mark the old one `superseded` with `superseded-by`, and set `supersedes` in the new one.

## Flag conflicts

When your work contradicts an accepted RFC or ADR, name it and say why it is worth reopening.
