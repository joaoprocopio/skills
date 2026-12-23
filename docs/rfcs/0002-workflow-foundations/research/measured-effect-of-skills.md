# Do skills and workflows measurably help a coding agent?

Written guidance changes what an agent does. It improves results less often, and it usually costs more tokens and time. A public benchmark now compares three of the workflows that the [design doc](https://github.com/joaoprocopio/skills/issues/5) discusses, so its sentence "No benchmark compares these flows" no longer holds.

Research for [Benchmarks](https://github.com/joaoprocopio/skills/issues/28) and [What each existing workflow covers](https://github.com/joaoprocopio/skills/issues/31), done on 2026-12-22. It is early input for both tickets and closes neither.

Most of these studies measure solved or merged tasks. None of them measures whether the owner still understands the code.

## Workflows against the plain agent

| Source | Compared with the plain agent | Result | Main limit |
| --- | --- | --- | --- |
| [Thangarajah et al. 2026](https://arxiv.org/abs/2612.26833) | Superpowers, Matt Pocock, and Addy Osmani on 500 SWE-bench Verified tasks | 76.4% plain, 89.2% Superpowers, 79.0% Matt Pocock, 78.6% Addy Osmani. The last two gains are not statistically detectable. In a second experiment, 9 of 54 settings improve significantly, all on SWE-bench Verified, and none declines significantly | One run per task and setting. Only the library runs got an extra instruction to follow the workflow. The second experiment uses three open-weight models |
| [Olson 2026](https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent/) | Superpowers on Codex, 42 issues | Sol, the strongest model, fell from 65.5% to 54.8%, and its median estimated cost per issue rose from $0.75 to $2.19. Terra fell from 56.0% to 53.6%, and Luna rose from 27.4% to 34.5% | The post gives no error range for these rates. The author works at OpenAI, and [his methods](https://github.com/rhiever/superpowers-benchmark/blob/HEAD/docs/methods.md) removed the interactive approval steps |
| [Uvik](https://uvik.net/blog/spec-driven-development-benchmark/) | Spec Kit, BMAD, OpenSpec, and Kiro on 50 tickets | Merged: 80%, 82%, 84%, and 82%, against 72% plain. Only the OpenSpec gap exceeds the study's noise band of 10 points. Reviewers found 0.39 to 0.57 defects per merged ticket, against 0.86. Median time to merge was 36 to 55 minutes, against 29 | A company that sells AI development services ran it on private client code, with one model |
| [Krupa](https://bartlomiejkrupa.dev/articles/does-superpowers-beat-no-plugin/) | Superpowers on 12 tasks, 192 runs | On a new function, the agent wrote the test first in 8 of 8 runs, against 1 of 8, and the code was correct in both. On a bug fix, it added a regression test in 8 of 8 runs, against 4 of 8. Mean cost per task was 1.33 times the plain cost | Very small tasks, one model |

## Skills

- **Curated skills help on average.** [SkillsBench](https://arxiv.org/abs/2602.12670) covers 87 tasks in 8 domains and 18 configurations. The average pass rate rose from 33.9% to 50.5%. On its 16 software engineering tasks, the rate rose by 11.6 points, from 37.6% to 49.2%. These numbers come from version 4 of the paper. Versions 1 and 3 report 4.5 points for software engineering, on an older task set with fewer configurations.
- **Focused skills beat exhaustive bundles** in the same benchmark. The groups hold different tasks, and the group with the longest skills holds only five, so this is a correlation.
- **Skills that the agent wrote for itself scored below no skills** in the same benchmark, by 8.1 to 11.5 points. The authors tested this on three of the 18 configurations. Their audit of a small sample of runs found that the agent often never opened the skills, so the result does not measure skill quality alone.
- **Most public skills had no detectable effect.** In [SWE-Skills-Bench](https://arxiv.org/abs/2603.15401), 92 of 98 skills had no statistically significant effect, four helped, and two harmed. Each skill had ten tasks, with one run per condition in each of four configurations, so a small effect could go unseen. These numbers come from version 2 of the paper. Version 1 tested 49 skills.
- **A skill can fail to load.** In [Vercel's evals](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals), the agent never invoked a Next.js documentation skill in 56% of cases, and the pass rate stayed at the 53% baseline. An explicit instruction to use the skill raised the pass rate to 79%.

## Context files

- [Gloaguen et al. 2026](https://arxiv.org/abs/2602.11988) found no general gain in success from files such as `AGENTS.md`, and over 20% more inference cost on average. The cost increase was 20% and 23% for generated files on two benchmarks, and at most 19% for files that developers wrote. Agents followed the instructions, and repository overviews did not help.
- [A study of 124 pull requests](https://arxiv.org/abs/2601.20404) found a 28.64% lower median runtime and 16.58% fewer median output tokens with `AGENTS.md`. Median total tokens did not fall, and the study did not evaluate whether the code was correct. The direction of the cost is therefore not settled.

## Process instructions

- **TDD.** In [TDAD](https://arxiv.org/abs/2603.17973), general TDD instructions raised the share of existing tests that broke from 6.08% to 9.94%. TDD instructions plus a map of the tests to check cut it to 1.82%. The share of patches that broke at least one test did not fall, and neither change solved more tasks. This experiment used one small model on 100 tasks from SWE-bench Verified.
- **Test first.** In Thangarajah et al., one library raised failing-test-first behaviour to 92% of sessions, from under 9% without a library. That setting solved only 0.6 points more tasks, which is not a significant gain.
- **Verification scope.** In the same study, the authors changed Superpowers to list the requirements and track each one through verification. With one model on SWE-bench Pro, the changed library solved 11.3 points more tasks than the original and 9.2 points more than the plain agent. On SWE-bench Verified, it gained 0.2 points over the original, which is not significant.

## How authors arrive at their skills

- **Anthropic** advises [evaluations before extensive documentation](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices.md): run the task without a skill, record the failures, build three test scenarios, and write the minimum that passes them.
- **Jesse Vincent** asks Claude to [test new Superpowers skills on subagents](https://blog.fsck.com/2025/10/09/superpowers.md) with realistic scenarios that put pressure on them.
- **Addy Osmani** starts from established practice. [His pack](https://addyosmani.com/blog/agent-skills/) follows the phases of the development lifecycle and draws on Google's published practices. His post reports no test of the skills.

These are the authors' own accounts, and no controlled comparison was found.

## Not found

- A benchmark of pstack or GSD.
- Controlled evidence on work that spans many sessions, or on one developer's own workflow.

## How this was checked

A second agent opened every linked source except the two GitHub issues on 2026-12-23 and compared each claim with it. It read the Thangarajah et al. paper and the web pages in full, apart from the Anthropic guide, where it read only the section on evaluation. It read the other arXiv papers in part: the abstract, the main results, and the passages behind the claims above, and it did not rerun any study's analysis.
