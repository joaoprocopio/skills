# Skills

João Procópio's agent skills and output style, in one Claude Code plugin named `jp`.

## Install

Add the marketplace in Claude Code, then install the plugin:

```text
/plugin marketplace add joaoprocopio/skills
/plugin install jp@joaoprocopio
```

For cloud sessions, add the marketplace and the plugin at [claude.ai/customize/plugins](https://claude.ai/customize/plugins), then start a new session.

## What the plugin contains

- **`/jp:playwright`**: rules for end-to-end tests that do not flake.
- **`/jp:writing`**: steps and rules for clear technical prose.
- **`jp:Brief`**: an output style for short, plain replies.

While the plugin is enabled, `jp:Brief` replaces the output style from your settings. To use another style, disable the plugin, which also turns off its skills.
