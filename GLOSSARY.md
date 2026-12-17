# Skills

João Procópio's agent skills, and the workflow built from them.

## Language

**Repo doc**:
A Markdown file an agent reads to work in this repo, such as `README.md`, `AGENTS.md`, `CLAUDE.md`, or a file under `docs/`. Skills and their rule files are not repo docs.
_Avoid_: documentation, docs (when the skills are not meant)

**Piece**:
A skill that works and installs on its own, and that the workflow composes with other pieces.
_Avoid_: module, component

**Composition plugin**:
The plugin that installs the whole workflow by depending on every piece. It holds only what ties the pieces together, never a copy of a piece.
_Avoid_: bundle, meta-plugin

**RFC**:
A proposal about what the repo or the workflow does, discussed before it is decided. It ends accepted, postponed, or declined.
_Avoid_: design doc, spec, out-of-scope note

**ADR**:
A record of how something is built, written after the decision is made, for a decision that is hard to reverse, surprising, and the result of a real trade-off.
_Avoid_: decision log

**Pointer**:
A one-line entry in a repo doc that says when to read another file and where it is.
_Avoid_: link, reference
