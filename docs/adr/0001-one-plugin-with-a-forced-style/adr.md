---
status: accepted
date: 2026-12-23
superseded-by:
supersedes:
rfc:
paths: [".claude-plugin/", "output-styles/"]
---

# Ship everything as one plugin that forces its output style

In the context of a marketplace that carries skills and an output style, facing cloud sessions that do not read the owner's local settings, we chose one plugin named `jp` with `force-for-plugin: true` over one plugin per skill, to get one namespace and the Brief style in every session, accepting that nobody can install a skill without the style.

## Considered options

- **One plugin per skill**: each part installs alone, but each gets its own namespace, such as `writing:writing`.
- **Several plugins that share the manifest name `jp`**: one namespace and separate installs. It worked in a local session, but nobody tested whether claude.ai syncs plugins that share a name.
- **An optional style**: each person picks `jp:Brief`, and each cloud environment or repo needs its own `outputStyle` setting.

## Consequences

Claude Code scans `skills/` and `output-styles/` at the repo root, so every file added there ships to everyone who installs `jp`.
