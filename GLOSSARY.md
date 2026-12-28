# Skills

João Procópio's agent skills, and the workflow built from them.

## Language

**Owner**:
João Procópio, who maintains this repo and decides when engineers need conflicting things from the workflow.
_Avoid_: maintainer, author

**Engineer**:
A person who drives a piece of work with the workflow, and can judge whether the evidence shows that the work is done. Judgment sets the limit, not job title or seniority. The owner is also an engineer.
_Avoid_: user, developer, technical person

**Repo doc**:
A Markdown file an agent reads to work in this repo, such as `README.md`, `AGENTS.md`, `CLAUDE.md`, or a file under `docs/`. Skills and their rule files are not repo docs.
_Avoid_: documentation, docs (when the skills are not meant)

**RFC**:
A proposal about what the repo or the workflow does, discussed before it is decided. It ends accepted, postponed, or declined.
_Avoid_: design doc, spec, out-of-scope note

**ADR**:
A record of how something is built, written after the decision is made, for a decision that is hard to reverse, surprising, and the result of a real trade-off.
_Avoid_: decision log

**Pointer**:
A one-line entry in a repo doc that says when to read another file and where it is.
_Avoid_: link, reference

**Capability**:
Something the workflow needs to happen, named without the mechanism, such as "isolate this work".
_Avoid_: contract, port, role, intent

**Binding**:
The mechanism that a repo or a person chose for a capability, such as a git worktree for "isolate this work". The pair follows the ports and adapters pattern.
_Avoid_: adapter, provider, wiring
