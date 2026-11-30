# Playwright Best Practices

An agent skill for writing deterministic, flake-free end-to-end tests with Playwright: waits, selectors, test data, fixtures, structure, and config.

## Install

```bash
npx skills@latest add joaoprocopio/playwright-best-practices
```

Or, in Claude Code, install it as a plugin:

```
/plugin marketplace add joaoprocopio/playwright-best-practices
/plugin install playwright-best-practices@joaoprocopio
```

## Reference

- **[playwright](skills/playwright/SKILL.md)**: four non-negotiable principles (independent, deterministic, fully parallel, flakes fail the run), the config that encodes them, and one rule file per area.
