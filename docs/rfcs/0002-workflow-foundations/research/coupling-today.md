# Coupling today

Research for [Coupling today](https://github.com/joaoprocopio/skills/issues/13), read on 2026-12-19.

All three projects bind to concrete tools, and each one makes a different part replaceable:

- **Matt Pocock** makes the issue tracker replaceable. A setup skill writes prose into `docs/agents/*.md` in the user's repo, and the skills stay unchanged. The names `GLOSSARY.md`, `docs/adr/`, and `.out-of-scope/` stay fixed in the skill text.
- **pstack** makes the model replaceable, with one user-level rule file. It is written for Cursor, and an adapter file maps Cursor names and paths to Claude Code. The forge (GitHub or Origin), the PR conventions, and the use of a second plugin have no setting.
- **Addy Osmani** makes the harness replaceable, with portable skills, command wrappers for three harnesses, and setup guides for the others. There is no setup skill and no config file. At least three skills yield to a convention the project already has, but the `/build auto` command looks for specs only at fixed paths.

In each project the indirection stops short of some text or code that keeps the original binding. In Matt Pocock's skills it is the glossary and ADR names inside the skill text. In pstack it is a bundled script and the steps that call the second plugin. In Addy Osmani's pack it is the wrapper commands. Several of the inferred breakages below come from those places.

## Comparison

| | Matt Pocock | pstack | Addy Osmani |
| --- | --- | --- | --- |
| Harness | Neutral text, but it names the "Skill tool" and sub-agents | Cursor, with an adapter for Claude Code | Neutral skills, with command wrappers for three harnesses |
| Issue tracker | GitHub, GitLab, or local files as templates, anything else as prose | No configured tracker in the main skills, configurable in the optional Benny pack | `tasks/todo.md` by default, or any tracker named by the project's rules or the user |
| Forge CLI | `gh` or `glab`, from the tracker file | `gh`, or Origin's `origin` | Little: `gh` tips in a checklist, GitHub Actions examples |
| Fixed files | `GLOSSARY.md`, `docs/adr/`, `.out-of-scope/`, `docs/agents/` | `.cursor/skills/`, `~/.cursor/rules/pstack-models.mdc`, `~/.cursor/projects/` | `SPEC.md`, `tasks/plan.md`, `tasks/todo.md`, `CONSTRAINTS.md` |
| Models | Not named in the skills read | Named slugs, configurable per role | Named in one shared reference file, which is also copied into a skill |
| Needs another plugin | No | `cursor-team-kit`, for some steps | No |
| How a user adapts it | Setup skill, editable files in the repo, or a copied install | Model rule, harness adapter, personal mode skill, or fork | Project rules file, persona override, or copied files |
| Scope of the config | Per repo only | Per user for models | None of its own |

## Versions read

Paths below are relative to these roots. A path with `:n` is a line number at that commit.

- **Matt Pocock**: [`mattpocock/skills` at `6634aff`](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb), 70 commits after tag `v1.3.2`. The setup skill was also compared with the released `v1.3.1` and `v1.3.2` tags, for the legacy glossary rename only.
- **pstack**: [`cursor/plugins` at `37a77f7`](https://github.com/cursor/plugins/tree/37a77f767cd0a409a746e00bff005f6a9166d218/pstack), folder `pstack/`, version 0.15.51.
- **Addy Osmani**: [`addyosmani/agent-skills` at `6d9652e`](https://github.com/addyosmani/agent-skills/tree/6d9652ef3c1d10676d2bd61284e66c86cd3c6b41), version 0.6.20.

Each section separates **Read** (the text says it) from **Inferred** (a consequence worked out from the text). No skill or script was run, so every breakage is either documented by its author or inferred.

## Matt Pocock

### Couplings (read)

- **Tracker and CLI.** The default posture is GitHub (`skills/engineering/setup-matt-pocock-skills/SKILL.md:42`). The GitHub template says to use `gh` for everything, and some commands need `gh` 2.94 or later, with a `gh api` fallback (`issue-tracker-github.md:3`, `:10-11`). The GitLab template uses `glab` (`issue-tracker-gitlab.md:3`).
- **Local tracker.** Files go to `.scratch/<feature-slug>/`, with `spec.md` and `issues/<NN>-<slug>.md` (`issue-tracker-local.md:7-9`). `to-tickets` repeats that path in its own text (`skills/engineering/to-tickets/SKILL.md:62`), and `code-review` looks for specs in `docs/`, `specs/`, or `.scratch/` (`skills/engineering/code-review/SKILL.md:31`).
- **Labels.** Triage uses five role names that a table maps to real labels (`setup-matt-pocock-skills/triage-labels.md:5-11`). The `wayfinder:map` and `wayfinder:<type>` labels are fixed in the skill (`skills/engineering/wayfinder/SKILL.md:21`, `:65`).
- **Domain files.** `GLOSSARY.md` is named directly in `tdd` (`SKILL.md:10`), `diagnosing-bugs` (`SKILL.md:10`), `pr` (`SKILL.md:37`), `triage` (`SKILL.md:76`), `improve-codebase-architecture` (`SKILL.md:14`, `:25`), and `domain-modeling` (`SKILL.md:16-40`). The last two also name `docs/adr/`. `wait-what` and `ask-matt` name `GLOSSARY.md` too.
- **Rejected requests.** `triage` writes rejected enhancements to `.out-of-scope/` (`skills/engineering/triage/SKILL.md:85`).
- **Harness.** Skills call each other with "Call the Skill tool with ...". The author argues that this wording is neutral, because most harnesses expose skills as a tool (`.agents/invocation.md:16`). `code-review`, `research`, `implement-spec`, `improve-codebase-architecture`, and `wayfinder` (for research tickets) tell the agent to use sub-agents. `ask-matt` routes the user with `/clear` and `/compact` (`skills/engineering/ask-matt/SKILL.md:74-77`). User-only skills are marked twice, with `disable-model-invocation` for Claude Code and `agents/openai.yaml` for Codex (`.agents/invocation.md:5`, `:10`).
- **Desktop and network.** `improve-codebase-architecture` opens an HTML report with `xdg-open`, `open`, or `start`, and loads Tailwind and Mermaid from CDNs (`SKILL.md:39-41`, `HTML-REPORT.md:13-15`). `wizard` produces a bash script.

### How a user adapts it (read)

1. **`/setup-matt-pocock-skills`.** It inspects the repo, then asks about tracker, labels, and domain layout (`SKILL.md:19-63`). It writes `docs/agents/issue-tracker.md`, `domain.md`, and `triage-labels.md`, plus an `## Agent skills` block in `CLAUDE.md` or `AGENTS.md` (`SKILL.md:65-118`). The files are meant to be edited by hand later (`SKILL.md:122`).
2. **"Other" trackers.** The user describes the workflow in a paragraph and the skill records it as prose (`SKILL.md:47`, `:118`). The project refuses templates for Jira, Linear, and others, because each one fixes a CLI shape that its author would have to maintain (`.out-of-scope/mainstream-issue-trackers-only.md:9-17`).
3. **Operations named by intent.** Each tracker file defines what "publish to the issue tracker" and "fetch the relevant ticket" mean, and has a "Wayfinding operations" section (`issue-tracker-github.md:33-50`). The skills use those phrases in place of commands.
4. **Missing config.** Skills that need the tracker tell the user to run setup (`to-spec/SKILL.md:9`, `to-tickets/SKILL.md:11`, `code-review/SKILL.md:13`, and also `triage`, `wayfinder`, and `implement-spec`). Skills that only use the glossary carry on without it (`.agents/adr/0001-explicit-setup-pointer-only-for-hard-dependencies.md:7-8`).
5. **Personal preferences.** They belong in the user's `CLAUDE.md` or `AGENTS.md`, or in a fork (`SCOPE.md:10`). The skills.sh install gives editable copies, while the plugin updates itself (`README.md:27`).

### What breaks

Documented by the author:

- **Codex in a repo that has `CLAUDE.md`.** Setup edits `CLAUDE.md` when it exists, so the block lands in a file Codex does not read. The workaround is manual (`docs/engineering/setup-matt-pocock-skills.md:61-63`).
- **No user-level config.** Every repo carries its own copy (`docs/engineering/setup-matt-pocock-skills.md:76-78`).
- **Upgrades.** Version 1.3.0 renamed `CONTEXT.md` to `GLOSSARY.md`, and the skills look only for the new name (`CHANGELOG.md:75-77`). The setup skill offers to rename the old file from 1.3.2 on (`SKILL.md:25`, `CHANGELOG.md:27`). The 1.3.1 setup skill does not.
- **Stale tracker files.** A `docs/agents/issue-tracker.md` from an old release can drift from newer skills, and re-running setup is the fix (`docs/engineering/setup-matt-pocock-skills.md:57-59`).
- **Trackers without native blocking links.** `wayfinder` infers the dependency graph from text, and the user corrects it (`docs/engineering/wayfinder.md:78`).
- **Missing `wayfinder:` labels on GitHub.** Setup does not create them, and `gh issue create --label` fails on a missing label (`docs/engineering/setup-matt-pocock-skills.md:70`).
- **Name collisions.** A built-in `/code-review` or `/research` can shadow the skill. The fix is the plugin prefix or a setting, not a rename (`.out-of-scope/harness-name-collisions.md:3-20`).

- **Limited sub-agent support.** `implement-spec` is "only a slower `implement`" on a harness that runs sub-agents one at a time (`docs/engineering/implement-spec.md:22`).

Inferred:

- **A glossary or ADR folder somewhere else.** Setup asks about one context or several, not about another file name or location (`SKILL.md:61-63`). A user can edit `docs/agents/domain.md` to name `docs/glossary.md`, but at least six skills still name `GLOSSARY.md` in their own text. The two texts then disagree. Which one an agent follows was not tested. `domain-modeling` says to create `GLOSSARY.md` when none exists (`SKILL.md:40`), so a second glossary is possible.
- **The pointer depends on the instruction file.** Outside the setup skill, no skill text under `skills/` names a `docs/agents/` path. They say the tracker "should have been provided to you". If the harness does not load the `## Agent skills` block, or a sub-agent does not receive it, the skill gives no path to look up, and its text says to tell the user to run setup. The agent could still find `docs/agents/` by searching. Whether any harness withholds the block from sub-agents was not checked.
- **No sub-agents or no skill tool.** A search of the engineering and productivity skills found no fallback for a harness without them. How an agent would improvise was not tested.

One conflict inside the source is about labels: the docs page says setup does not create triage labels (`docs/engineering/setup-matt-pocock-skills.md:65-67`), while the skill says to create each configured label the tracker lacks (`SKILL.md:108`). The skill is the text that runs.

## pstack

### Couplings (read)

- **Harness.** The text uses Cursor names: the `Task` tool, `AskQuestion`, `subagent_type: generalPurpose`, `environment: "cloud"`, and `/loop`. `swarm` starts its workers as Cursor cloud agents by default (`skills/swarm/SKILL.md:27`). `shipping` and `autopilot-full` also call for cloud agents (`skills/poteto-mode/playbooks/shipping.md:5`, `autopilot-full.md:8`).
- **Models.** Defaults are named slugs, such as `claude-opus-5-5-xhigh-fast` and `gemini-4-neon-xhigh` (`skills/poteto-mode/SKILL.md:90-92`, `agents/poteto-agent.md:5`).
- **Paths.** Generated skills go to `.cursor/skills/` (`skills/create-verification-skill/SKILL.md:25`, `skills/automate-me/SKILL.md:69`). Chat history is read from `~/.cursor/projects/<slug>/agent-transcripts/` (`skills/recall/SKILL.md:15`).
- **Other plugins.** `/deslop`, `control-ui`, and `control-cli` come from `cursor-team-kit`, and `create-skill` is built into Cursor (`README.md:263-269`). The PR playbook runs `/deslop` before commit (`skills/poteto-mode/playbooks/opening-a-pr.md:5`).
- **Forge.** Playbooks use `gh`, or Origin's `origin` CLI when it resolves the repo, and never require Graphite (`skills/poteto-mode/playbooks/shipping.md:5`, with `playbooks/` and `scripts/` below relative to `skills/poteto-mode/`). The PR watcher covers GitHub only (`playbooks/babysit.md:6`), and accepts only `github.com` in remotes and PR URLs (`skills/poteto-mode/scripts/watch-pr/github.ts:178`, `:198`).
- **Runtimes.** The watcher starts with `#!/usr/bin/env bun` (`scripts/watch-pr/watch-pr:1`). The worktree audit calls `jq` and `rg` (`scripts/worktree-audit.sh:65`, `:115`). `statechart` needs recent Node, Bun, or Deno, and its first TLA+ run installs Java and TLC through `mise` (`skills/statechart/SKILL.md:13`, `:23`).
- **Conventions.** PR titles follow `type(scope): subject`, PRs open ready and never as drafts, and the body has six fixed headings (`skills/poteto-mode/worker.md:8-10`).
- **Single-purpose skills.** `make-bot-ui` targets Grok Bot, Cursor webhooks, and Tailscale (`skills/make-bot-ui/SKILL.md:4-6`, `:37`).

### How a user adapts it (read)

1. **`/setup-pstack` for models.** It writes `~/.cursor/rules/pstack-models.mdc`, one line per role, or `~/.claude/rules/pstack-models.md` in Claude Code (`docs/harness/claude-code.md:47`). A missing line falls back to the skill default, and `inherit-parent` or `auto` runs the role on the chat's model (`skills/setup-pstack/SKILL.md:46-68`). If the tool rejects a slug, a fallback order applies (`skills/poteto-mode/SKILL.md:96`).
2. **Claude Code adapter.** `docs/harness/claude-code.md` maps tools, sub-agent fields, models, and paths, and says to skip Cursor-only steps with a one-line note (`:5-68`). A generator builds a separate Claude Code tree that inserts a pointer to the adapter into 23 of the 60 `SKILL.md` files. It fails if a Cursor name on its list is used in a skill and missing from the adapter (`../scripts/generate-pstack-harness-trees.mjs`, the `TERMS` list and the `problems` check).
3. **`/automate-me` for style.** It drafts a personal `-mode` skill from chat history, to use next to `poteto-mode` (`README.md:275-279`).
4. **`/create-verification-skill` for the app.** It inspects the repo and generates the launch, drive, and evidence steps as a project skill (`skills/create-verification-skill/SKILL.md:9-36`). This moves a project-specific binding out of the shared skill.
5. **Benny, the optional Slack automation.** It has the only config file found that covers repository URL, tracker type, adapter skill, labels, and paths (`automations/benny/templates/configuration.example.yaml:20-51`). It runs only on Cursor (`README.md:287-289`).

A search of the skills, the guide, and the setup skill found no setting for the forge, PR conventions, output paths, or the `cursor-team-kit` dependency. Origin is picked by detection. The stated routes are a fork or a personal mode (`README.md:13`, `:275-279`).

### What breaks

Documented by the author:

- **Harnesses other than Cursor and Claude Code.** Other tools can read the skills, but sub-agents, per-role models, custom modes, and `/loop` may not work (`skills/poteto-help/SKILL.md:48`).
- **Claude Code.** Automations, Bugbot, and cloud agents are skipped or downgraded: a cloud agent becomes a worktree sub-agent, and a Gemini panel seat runs on the session model (`docs/harness/claude-code.md:24`, `:36`, `:61-68`). Skills run by reading the file, because the `Skill` tool refuses most of them (`:12`).
- **No `cursor-team-kit`.** The README says to install it for the full set (`README.md:269`). Without `/deslop`, the guide says to ask for the same cleanup in plain words (`docs/guide/05-build-and-clean.md:59`).
- **Old model rules.** A rule written before a default changed keeps the old default until setup runs again (`README.md:283`).

Inferred:

- **The adapter does not reach scripts.** `scripts/worktree-audit.sh:74` hard-codes `$HOME/.cursor/projects/`, and the Claude Code tree ships an identical copy. The script never reads `~/.claude/projects/`, so it cannot see a Claude Code session. From the code, a worktree with no tracked edits that is merged, or whose branch has a merged or closed PR, gets the bucket `safe` (`:120-126`), even if a Claude Code session is using it. This was not run. The playbook calls the bucket advice, and tells the agent to check every candidate against the pinned and active chats from the user or sidebar (`playbooks/worktree-cleanup.md:4`). Its later steps also pause on in-use worktrees (`:6`).
- **Missing `rg` or `jq`.** The same script sends those errors to `/dev/null` (`:65-68`, `:115`). From the code, it would report no recent chat without `rg`, and no PRs without `jq`.
- **GitLab, Bitbucket, or GitHub Enterprise.** A search of pstack for GitLab, `glab`, Bitbucket, and Enterprise found nothing. On GitHub Enterprise, the watcher would reject the host when it reads the remote or the PR URL, even if `gh` works there.
- **No Gemini or no second vendor.** `arena` never takes its judge from the parent's vendor, and can skip the judge when the pool's models are rejected (`skills/arena/SKILL.md:28`). The Claude Code adapter offers only Claude model names and sends every other slug to the session model (`docs/harness/claude-code.md:35-36`). With a Claude session model, no cross-vendor judge is available.
- **`cursor-team-kit` in Claude Code.** The repo's Claude Code marketplace lists only `origin-apps` and `pstack` (`../.claude-plugin/marketplace.json:7-18`), and the adapter has no row for the kit. The PR playbook would then call a `/deslop` that the same marketplace does not offer.
- **A team that uses draft PRs or its own PR template.** `worker.md` sets the opposite convention, and says that a kickoff message overrides a rule only when it does so explicitly (`worker.md:1`).

## Addy Osmani

### Couplings (read)

- **Pipeline files.** `/spec` writes `SPEC.md` at the root (`.claude/commands/spec.md:20`), and `/plan` writes `tasks/plan.md` and `tasks/todo.md` (`.claude/commands/plan.md:17`). `/build auto` accepts a spec only at `SPEC.md`, a root `SPEC-<change>.md`, `docs/SPEC.md`, or under `spec/`, and stops otherwise (`.claude/commands/build.md:32`). CI enforces the allowed paths in 14 listed files, and the script cites a pull request that moved one side only (`scripts/validate-artifact-paths.js:7-12`, `:35-69`).
- **Other files.** `CONSTRAINTS.md` at the root (`skills/constraint-driven-development/SKILL.md:95`), `docs/ideas/` (`skills/idea-refine/SKILL.md:39`), and `docs/decisions/` for ADRs (`skills/documentation-and-adrs/SKILL.md:48`).
- **Harness.** Skills use only Agent Skills frontmatter, and vendor fields are banned at the top level (`docs/advanced-per-agent-configuration.md:3-7`). Command wrappers exist in three folders: `.claude/commands/`, `.gemini/commands/`, and `commands/` (`README.md:350-360`).
- **Claude Code names.** The Claude commands call skills with the `agent-skills:` plugin prefix (`.claude/commands/build.md:6`). `/ship` uses the Agent tool and falls back to running personas one by one (`.claude/commands/ship.md:12-20`). Two optional hook sets are set up in `.claude/settings.json` (`hooks/SDD-CACHE.md:13`, `hooks/SIMPLIFY-IGNORE.md:19`). A third hook, `hooks/session-start.sh`, is for hosts without native skill routing, and the plugin does not wire it (`:5-8`). All three need `jq`.
- **Tools.** Browser testing depends on the Chrome DevTools MCP server (`skills/browser-testing-with-devtools/SKILL.md:10`, `:28-35`). CI examples are GitHub Actions with Node (`skills/ci-cd-and-automation/SKILL.md:56-88`). `/constraints` names Semgrep, gitleaks, osv-scanner, axe-core, Lighthouse, and others, and writes scripts to `package.json` (`.claude/commands/constraints.md:22`).
- **Other vendors' CLIs.** `doubt-driven-development` offers a second opinion through the Gemini or Codex CLI, checks that the tool works, and lets the user skip (`skills/doubt-driven-development/SKILL.md:124-134`).

### How a user adapts it (read)

There is no setup skill and no config file for the pack. The pack documents four ways to adapt it:

1. **Skills that yield to the project.** `planning-and-task-breakdown` uses the tracker named in `CLAUDE.md`, `AGENTS.md`, or by the user, but always keeps `tasks/plan.md` (`SKILL.md:145`, `:161-164`). `spec-driven-development` keeps the format and location of an external spec tool such as OpenSpec (`SKILL.md:153-157`). `documentation-and-adrs` matches the existing ADR folder, format, and numbering first (`SKILL.md:36-44`).
2. **Persona override.** A `code-reviewer`, `security-auditor`, or `test-engineer` defined in `.claude/agents/` or `~/.claude/agents/` takes precedence over the one in the pack (`.claude/commands/ship.md:27`).
3. **Install guide per harness.** `docs/*-setup.md` covers each one by hand, for example syncing into `.cursor/skills/` (`docs/cursor-setup.md`). Shared checklists are copied into each skill so that a single-skill install still works (`scripts/sync-shared-references.js`, header comment).
4. **Local copies.** Runtime controls such as tool limits belong in the user's own copy or a separate adapter file (`docs/advanced-per-agent-configuration.md`, "Where vendor fields belong"). Generating those adapters is only a proposal (same file, "Status").

A contributor rule keeps new bindings out: a step that cannot be justified without naming a model or one agent's private tool does not belong in a skill, and the skill should describe the capability (`docs/skill-anatomy.md:163`). One shipped reference still names Claude Code's `Explore` agent and Haiku (`references/orchestration-patterns.md:113`).

### What breaks

Documented by the author:

- **No lifecycle commands in Codex or Copilot CLI.** The user names the skill instead (`docs/codex-setup.md:35`, `docs/copilot-cli-setup.md:43`).
- **Antigravity.** In affected `agy` 1.1.x releases the converted commands do not appear. `/build auto` and the automatic `/ship` fan-out have no equivalent (`docs/antigravity-setup.md:48-61`).
- **OpenCode.** The guide says to copy `.opencode/commands/*.md`, then notes that the files do not exist on `main` (`docs/opencode-setup.md:179-182`).
- **Cursor.** Persona files in `agents/` do not load by themselves (`docs/cursor-setup.md`, "`agents/` directory").
- **Windsurf.** The setup pastes `SKILL.md` bodies into `.windsurfrules`, and advises two or three skills to stay within context limits (`docs/windsurf-setup.md`).

Inferred:

- **OpenSpec, or any spec outside the known paths.** The spec skill keeps the external location. `/build auto` says to look only at its known paths and to stop and point to `/spec` when none has a spec. An agent that follows both texts would stop, although a spec exists. This was not run, and the repo does not say where OpenSpec keeps its files. Plain `/build` has no such check.
- **Skills-only install in Claude Code.** `npx skills` installs the skills without the commands, as the getting-started guide notes (`docs/getting-started.md:190`). If the user copies the Claude commands by hand, the commands call `agent-skills:<name>`. That name may not resolve without the plugin.
- **No Chrome or no MCP support.** The setup section of the browser skill offers only the Chrome server. A search of that skill for Playwright, Cypress, Puppeteer, and fallback wording found nothing. Other files in the pack do mention Playwright, for E2E tests (`skills/ci-cd-and-automation/SKILL.md:43`, `references/testing-patterns.md:197`).
- **Projects without Node.** The constraint skill reads `pyproject.toml`, `go.mod`, and `Cargo.toml` (`SKILL.md:48`), and lists Python tools, but the command says to add the checks to `package.json` (`.claude/commands/constraints.md:22`), and the skill's script example is npm only.

## Limits

- **Nothing was run.** "What breaks" comes from reading. The strongest inference is the `worktree-audit.sh` bucket, which follows from the code. The OpenSpec and `/build auto` gap follows from two texts, and assumes that the agent obeys both. The weakest are those that depend on how an agent resolves conflicting instructions.
- **Harness behaviour was not checked.** Claims about Codex, Copilot CLI, Antigravity, Cursor, or Claude Code are what each author says. Their own docs were not opened for this ticket.
- **Not every file was read in full.** Setup skills, adapters, commands, and the cited files were opened at the cited lines. The rest was searched for tool, path, and CLI names, so "no fallback" and "not named" mean that the search and the parts read showed none.
- **Issues and pull requests were not opened.** Where an author summarizes user reports, this page cites the summary.
- **Drift.** Matt Pocock's commit is ahead of the latest release, so a plugin user may have older text.
