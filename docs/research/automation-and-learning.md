# Does delegating reading and writing cost the person the learning?

Often, but not inevitably. In experiments, people who hand the work over and accept the result usually understand it less than people who did it. People who use the same tools to get explanations often keep the learning, and sometimes learn more than people who worked without AI.

- **For the premise**: the closest study gave 54 computer science students either a coding agent or a chatbot that left the writing to them. The agent group understood its own code much less (d = 0.9). A study of 52 developers who learned a new library found a similar cost (d = 0.74).
- **Against the premise**: in a three-month trial with 133 patent lawyers, those who had an AI drafting tool did better afterward without it (0.32 SD). The whole gain went to senior lawyers. Short experiments on writing and on studying a new topic also found gains a day later (clear) and a week later (smaller, and not significant at 5%).
- **What changes the result**: whether the person asks for answers or for explanations, how much they already know, and whether the output works as an example to learn from. Only some of the evidence for these conditions is causal.
- **What nobody has measured**: no study found here tests, over months, what experienced engineers still understand and can do after they delegate to coding agents.

Research for [Automation and learning](https://github.com/joaoprocopio/skills/issues/14), done on 2026-12-19.

## What Hickey claims

In ["'AI' is Not a Tool"](https://gist.github.com/richhickey/a2e19ef3f6f69ca0cca617a8a0da2268) (full text read), Rich Hickey makes an argument from definitions and experience. He cites no studies. His claims separate into four:

1. A tool is something a person wields, with control, feedback, and continuous direction. That effort builds expertise and teaches the person about the task and the world.
2. An LLM is automation: the person makes a request, and it acts alone. What the person learns is how to game the current version of the automaton, and an update makes that obsolete.
3. A person who delegates reading misses "Pretty much everything". His list includes learning to write and to build an argument, noticing things, feeding the background mind, judging which authors to trust, and learning how to think.
4. Delegating code is a way to avoid writing it.

The [design doc](https://github.com/joaoprocopio/skills/issues/5) says that the cost, according to him, is losing the learning that comes from doing. That is a fair short form of claim 1, with three differences:

- His longest list of losses is about **reading**, not doing.
- He says that learning moves to a less durable subject, not only that it disappears.
- He does not discuss a person who asks the LLM to explain, or who studies its output. The evidence below differs most on that case.

The doc's lead on this ticket goes further than he does when it says that delegation "prevents" learning. He does not claim that skills a person already has will decay, either. That is a separate question, covered under [Skills the person already has](#skills-the-person-already-has).

## Evidence table

**Direction** is the result for the premise: "for" means that delegation cost learning. **Transfer** rates how well the study applies to a working engineer who delegates to coding agents. The rating is this document's judgment. It counts four features: professional participants, work like programming, an AI that does the work rather than assists, and an unassisted measure after weeks or more.

- **High**: all four. No study reaches this.
- **Medium**: at least two, one of which is work like programming.
- **Low**: anything else, or a serious design problem.

All effects are measured without AI unless the row says otherwise. A positive d or SD favours the AI group.

| Study | Design and sample | Measured | Result | Direction | Transfer | Read |
| --- | --- | --- | --- | --- | --- | --- |
| [Balepur et al. 2026](https://arxiv.org/pdf/2607.26375) | Randomized, 54 CS students, agent against a chatbot that gives only generic snippets | Questions on their own code, then extending it | Comprehension d = -0.9. Extension: no significant difference (p = 0.45) | For | Medium | Main text |
| [Shen and Tamkin 2026](https://arxiv.org/pdf/2601.20245) | Randomized, 52 developers, new Python library, chat assistant | Quiz right after the task | d = -0.74, p = 0.01 | For | Medium | Full text |
| [Oertel et al. 2026](https://arxiv.org/pdf/2611.24216) | Crossover, 35 students, academics, and developers | Finding bugs injected in their own, generated, and unseen code | 80% of bugs found in generated code, 88.5% in own code, 66.9% in unseen code | For, small | Medium | Main text |
| [Sankaranarayanan 2026](https://arxiv.org/pdf/2602.20206) | Randomized, 78 novices, Cursor with or without a forced explanation, or no AI | Fixing a bug injected in their own app | Fixed by 23% (AI), 62% (AI plus explanation), 69% (no AI) | For, with a remedy | Low, see reservations | Main text |
| [Qiao et al. 2025](https://arxiv.org/pdf/2511.02922) | Within-subject, 15 graduate students, Copilot on a legacy codebase | Comprehension questions | 7.27 of 15 with Copilot, 7.86 without, p = 0.59 | Null | Medium | Methods and main results |
| [Kazemitabaar et al. 2023](https://arxiv.org/pdf/2302.07427) | Randomized in matched pairs, 69 novices aged 10 to 17 (21 more dropped out), 10 sessions, Codex | Writing and changing code, one week later | d = 0.28 and 0.41, not significant | Null | Low | Results and limits |
| [Lehmann et al. 2025](https://arxiv.org/pdf/2409.09047) | Two lab experiments with novices (107 and 69), and field data on 113 students | Unassisted coding test, and later homework grades | Lab: no overall effect. Field: later grades fall with use | Mixed | Low | Main text |
| [Maier et al. 2026](https://arxiv.org/pdf/2605.04779) | Meta-analysis, 10 programming-education studies, 1,069 learners | Exams | g = -0.06 (CI -0.36 to 0.24) without AI in the exam, 0.76 with it | Null | Low | Main text |
| [Autor et al. 2026](https://research.google/pubs/does-ai-assistance-enhance-or-erode-expertise-evidence-from-a-three-month-field-experiment-in-patent-drafting/) | Randomized, 133 patent lawyers, three months on the job | Revising an application | 0.32 SD overall, 0.45 SD for seniors, no average gain for juniors | Against, for seniors | Medium | Abstract |
| [Brynjolfsson et al. 2024](https://arxiv.org/pdf/2304.11771) | Staggered rollout, 5,172 support agents | Chat time during AI outages | Faster than before the AI, more so after longer exposure | Against | Low | Abstract and learning section |
| [Contractor and Reyes 2026](https://arxiv.org/pdf/2607.08849) | Randomized, 211 undergraduates, unfamiliar technical topic | Test and essay, one week later | 0.21 SD (p = 0.07) and 0.24 SD (p = 0.08) | Against | Low | Main text |
| [Lira et al. 2026](https://arxiv.org/pdf/2502.02880) | Three randomized experiments (2,238, 2,997, and 2,003 adults), cover letters | Writing a new letter, some one day later | d = 0.38 against practice alone, 0.41 a day later | Against | Low | Main text |
| [Kestin et al. 2025](https://pubmed.ncbi.nlm.nih.gov/40537565/) | Randomized, college physics, designed AI tutor against active-learning class | Learning test | More learning in less time | Against | Low | Abstract |
| [Bastani et al. 2025](https://hamsabastani.github.io/education_llm.pdf) | Randomized by classroom, nearly 1,000 high school students, maths | Exam right after practice | -17% with plain GPT-4, about zero with a hint-only tutor | For, with a remedy | Low | Main text |
| [Liu et al. 2026](https://arxiv.org/pdf/2604.04721) | Three randomized experiments, 1,222 adults, fractions and reading | Next problems, right after | d = -0.45, -0.20, and -0.42 | For | Low | Main text |
| [Strömberg et al. 2026](https://conference.nber.org/conf_papers/f240545.pdf) | Difference-in-differences, 26,811 secondary students, 30 months | Closed-book and entrance exams | Monthly exams -20%, entrance exams -18% and -24% | For | Low | Introduction and identification |
| [Melumad and Yun 2025](https://pubmed.ncbi.nlm.nih.gov/41163786/) | Seven experiments, 10,462 people, LLM summary against web links | Advice they then wrote | Sparser, less original advice. No effect size in the abstract | For | Low | Abstract |
| [Kosmyna et al. 2025](https://arxiv.org/pdf/2506.08872) | 54 people, essays with an LLM, search, or nothing, plus EEG | Quoting their own essay | 15 of 18 LLM users failed, against 2 of 18 in each other group | For | Low | Abstract, quoting results, and limits |
| [Casner et al. 2014](https://gwern.net/doc/technology/2014-casner.pdf) | 16 airline pilots in a simulator, no control group | Flying with automation off | Hand skills mostly intact, cognitive skills worse | For, by type of skill | Low | Full text |
| [Budzyń et al. 2025](https://pubmed.ncbi.nlm.nih.gov/40816301/) | Before and after, 1,443 colonoscopies without AI | Detection of adenomas | 28.4% before AI exposure, 22.4% after | For | Low | Abstract |
| [Pedersen et al. 2026](https://pubmed.ncbi.nlm.nih.gov/42235541/) | Prospective, 13 endoscopists, 5,013 colonoscopies | Detection of polyps after AI was removed | No significant change | Null | Low | Abstract |

Medium does not mean strong. Balepur tested an agent on programming, but with students, in one session. Shen and Tamkin tested programming with working developers, but with a chat and an immediate quiz. Oertel mixes professionals with students, and also used a chat. Qiao used Copilot on an existing codebase, with 15 students. Autor tested professionals after three months, on complex writing rather than code.

## Programming

### Evidence for the premise

**Agents and understanding of one's own code.** In Balepur et al., the agent group completed the first task better (d = 1.4) and faster. It then scored lower on questions about its own code. The gap was in recall (d = 1.3). The gap in reasoning about behaviour was smaller and not significant (d = 0.5, p = 0.08). When both groups extended their code with only the restricted chatbot, results were similar. The authors' regression attributes this to a trade: the agent left better code to build on, but less understanding. The comparison group also used AI, so the study tests who writes the code, not AI against no AI.

**Learning something new.** Shen and Tamkin gave professional and freelance developers up to 35 minutes with an unfamiliar library. The AI group scored 4.15 points lower on a 27-point quiz and was not significantly faster. The largest gap was in debugging, and the control group had met more errors along the way. Those breakdowns are exploratory. The control group scored higher at every level of coding experience, but only four people had one to three years. The assistant was a chat with GPT-4o, not an agent. The authors expect agents to be worse, and did not test it. The authors belong to Anthropic and its fellows program.

**The size of the gap on small tasks.** In Oertel et al., people found a bug in their own code in 32.5 seconds, in generated code in 41.6, and in unseen code in 87.2 (model estimates, p = 0.043 for own against generated). So reading, prompting, and integrating built most, but not all, of the understanding. Programming took 14.5 minutes with the LLM and 24.7 without it. The tasks were single methods. The authors say that the test may measure recall as much as comprehension.

### Evidence against the premise

- **Pooled exam results show no reliable loss.** Maier et al. find an effect near zero when the exam forbids AI. The interval is wide enough to hide a moderate loss or gain. The studies cover students, not professionals, and six of the ten are quasi-experiments.
- **Novices with a code generator held their ground.** In Kazemitabaar et al., they did as well on manual tests, and those with higher earlier scores did better a week later. They also made more errors when writing code in that later test (d = 0.51). The design alternated each AI-assisted task with a manual change to the code, so this was not pure delegation.
- **A legacy codebase showed no measurable drop.** Qiao et al. found similar comprehension with and without Copilot. With 15 people, the study could miss a real effect. Everyone worked without Copilot first, so practice may have hidden a loss.

## Reading and writing outside code

**The student experiments lean against the premise on average.** Contractor and Reyes pool 14 other randomized experiments that gave students AI and then tested them without it. The mean effect is a gain of 0.19 SD (CI 0.08 to 0.29). The pool includes tutors designed to teach, and excludes professionals, so it shows that AI help can teach, not that full delegation does.

**Reading supports the premise only in part.** Melumad and Yun report shallower knowledge from LLM summaries than from web links, even with the same core facts. Part of that is self-reported. Liu et al. (experiment 3) found lower scores on later reading questions after AI help. In the opposite direction, Contractor and Reyes found that students with AI moved time from writing to reading and searching, and tested better. Their first-session result (0.28 SD) is partly inflated by rule-breaking, which the authors put at 17% to 22% of it. None of these studies tests most of Hickey's list, such as judging authors, or feeding later ideas.

**Writing has the strongest counterexample.** In Lira et al., people had a lesson on writing principles, then practised with or without an AI that rewrote their text. The AI group made less effort and wrote better later without it. People who only looked at an AI example, and wrote nothing, improved as much (d = 0.37 against practice alone). So a good example can teach more than a short unaided attempt. The authors warn that this may not carry over to programming, where the final answer often hides the process. The paper is marked as not peer reviewed.

**Older memory research supports both sides.** A meta-analysis of 86 studies finds that people remember what they generate better than what they read, by 0.40 SD ([Bertsch et al. 2007](https://pubmed.ncbi.nlm.nih.gov/17645161/), abstract). This compares producing with reading, so it supports writing, and it does not show that reading a summary is worse than reading the source. [Grinschgl et al. 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8358584/) (abstract, experiment 3, and discussion read) ran three experiments with 172 students each on copying patterns. Offloading sped up the task and weakened memory. People who were forced to offload, but knew a memory test was coming, recovered almost all of the loss.

**The largest estimate needs the most caution.** Strömberg et al. followed students for up to 30 months, far longer than the experiments. The full drop in entrance exams took about two years to appear. Yet students chose whether to adopt AI, and reported the month afterward in a survey. The reported effects (1.3 to 1.5 SD) are very large for education. They also describe students who outsource homework, whose whole point is learning.

## Skills the person already has

Losing a skill is different from failing to gain one. The evidence on loss is thinner, and comes from outside software.

- **Disuse erodes skill.** A meta-analysis of 457 reports estimates that half of the initial gain is lost after about 6.5 months without use for accuracy, and 13 months for speed ([Tatel and Ackerman 2025](https://pubmed.ncbi.nlm.nih.gov/40455501/), abstract). It covers procedural skills with a motor component, and complete disuse. Programming with an agent is neither.
- **The kind of skill matters.** Casner et al. found that pilots kept scanning and control skills, and had more trouble with navigation and with diagnosing failures. Pilots whose minds wandered more made more navigation errors (r = 0.56). The authors suggest that active monitoring protects the skill. The study cannot show cause: it has 16 pilots, one measurement, and no group without automation. [Ebbatson et al. 2010](https://pubmed.ncbi.nlm.nih.gov/20099179/) (abstract) also link very recent practice to manual control.
- **Medicine disagrees with itself.** Budzyń et al. report a six-point drop after three months of exposure to AI. Pedersen et al. followed the same question prospectively and found no loss and no gain. The first is retrospective, and the second has only 13 doctors.
- **Use at work can also teach.** In Autor et al., three months of AI-assisted drafting improved senior lawyers' unassisted judgment, while juniors' scores split toward both extremes. In Brynjolfsson et al., support agents worked faster during AI outages than before the AI arrived. The authors call those estimates noisy, and outages are not random. Their table also shows significant differences before adoption, which weakens the causal reading. Both tools suggested text that the person still reviewed or sent.

## What changes the effect

| Condition | Evidence | Causal? |
| --- | --- | --- |
| Asking for explanations instead of answers | Shen and Tamkin: delegating patterns averaged under 40% on the quiz, and explanation patterns 65% or more. Lehmann: solution requests predict less understanding, explanation requests more. Liu: the loss sits with people who asked for answers. Oertel: heavy reliance with low engagement predicts worse comprehension. Contractor: gains last for people who used AI to explain, and fade for those who had it write | Mostly no. People chose how to use the tool, and some groups have two to seven people |
| A tool that withholds the answer | Bastani: a hint-only tutor removed the 17% loss, and did not beat working without AI | Yes, for high school maths. The tutor also had teacher-written solutions |
| Having to explain code before accepting it | Sankaranarayanan: 62% fixed the bug, against 23% without the step, for about 16 more minutes | Randomized, but see the reservations |
| Engagement exercises on generated code | [Kazemitabaar et al. 2024](https://arxiv.org/pdf/2410.08922) (abstract, results, and limits read): predicting values or planning each step did not improve later coding significantly, in studies of 82 and 42 people, and took about 1.8 to 2.7 times as long | Yes, with a null result |
| Reviewing with care | Balepur: people who reviewed each file understood more than those who auto-accepted, but still less than people who wrote. Qiao: high scorers went back and forth between writing and viewing 4.7 times as often | No |
| Prior expertise | Autor and Lehmann: people who know more benefit more. Balepur: background predicts comprehension in both groups. Bastani, Lira: no clear difference | Mixed. Subgroup results |
| Making delegation easier | Lehmann: copy and paste raised requests for solutions, and lowered understanding at the same amount of progress | Between experiments, exploratory |

Typing generated code by hand, instead of pasting it, made no notable difference in Shen and Tamkin. That observation points to thinking, rather than keystrokes, as what matters, but the groups had nine people each.

**Reservations about the explanation gate.** Sankaranarayanan's result is the most direct test of a remedy in code, and it needs independent confirmation:

- It has one author and one session, and the participants were novices.
- The paper reports a chi-square of 13.8. Recomputing it from the published counts (18, 6, and 16 of 26) gives 12.7. The conclusion survives, but the number does not match.
- The group without AI had met only 42% of the requirements, so the bug may not have been an equal regression for everyone.

## Productivity and perception are not learning

**Productivity.** Faster or better output says little about learning. Balepur, Qiao, Oertel, Bastani, and Sankaranarayanan all found better or faster assisted work without a matching gain in understanding. The reverse also holds: Shen and Tamkin found a learning cost with no significant speed gain.

**The code itself.** A harder-to-maintain artifact is not the likely explanation. In [Borg et al.](https://arxiv.org/abs/2507.00788v3) (abstract read), 151 people took part, 95% of them professionals. New developers extended AI-assisted code as fast and as well as other code. That study does not test what the original authors learned.

**Perception.** Self-reports are an unreliable measure of learning, though not always wrong:

- **Too optimistic**: students in Bastani did not notice that they had learned less. Lehmann found that AI raised perceived learning beyond the actual gain.
- **Roughly right**: agent users in Balepur knew that they understood less, and preferred the agent anyway. Ratings in Oertel tracked the measured results.
- **Wrong about speed**: in a randomized trial of 16 experienced open-source developers, they believed that AI had made them 20% faster, and it had made them 19% slower ([METR 2025](https://arxiv.org/pdf/2507.09089), abstract).

The one long study of professional engineers found here is a survey. [Vella and Blincoe 2026](https://arxiv.org/pdf/2605.23135) (abstract and introduction read) matched 95 engineers over six months. 82% reported less time on writing code, and work shifted toward directing and checking AI. It did not test skill.

## Still unknown

- **Long-term effects on engineers.** No study found here removes coding agents after months of use and tests understanding or skill against a control group.
- **Experienced engineers in familiar code.** The programming studies use new tools, small tasks, or codebases that people do not know. Whether an expert loses much by delegating routine work is open.
- **Real agent workflows.** Balepur used one agent and one small website. Parallel agents, long autonomous runs, plans, and pull request review have not been tested for learning.
- **Which delegation costs most.** No study compares delegating reading, design, writing, debugging, and review within the same work.
- **Whether remedies work for professionals.** Explanations, quizzes, and decision logs have little or no evidence with experienced engineers. The two programming interventions here disagree.
- **What is learned instead.** Supervising agents may teach skills that these tests do not measure, such as design judgment. Hickey says that this knowledge expires quickly. No study here tests that.
- **Whether lost detail matters.** Most tests ask for recall or unassisted work. If an agent is always available, some of that loss may be harmless. Debugging and oversight are where it is most likely to matter, and neither has been measured in real incidents.

## How the search stopped

The last two new sources changed nothing. [Brender et al. 2026](https://arxiv.org/pdf/2607.03303) (abstract and introduction read) found that a tutor that asks questions beat one that teaches prompting, which repeats the pattern above. Borg et al. measured the code, not its authors. "Main text" in the table means the abstract, methods, main results, and limits, without every appendix. The search was not a systematic review, and preprints make up most of the evidence on programming.

## Needs the owner

Automated access to the full text of each source below failed, and it was not forced. No finding above rests on its full text, and the Barcaui, Bassner, Kreijkes, and Alakmeh studies are not used as evidence.

| Source | Why it matters | Where to get it |
| --- | --- | --- |
| Autor et al., "Does AI Assistance Enhance or Erode Expertise?" | Best evidence against the premise in professionals. The full text would show attrition, usage, how seniority was defined, and funding, since Google Research lists the paper as its own. | [NBER PDF](https://www.nber.org/system/files/working_papers/w35720/w35720.pdf), or the [copy at MIT Economics](https://economics.mit.edu/sites/default/files/2026-10/Does%20AI%20Assistance%20Enhance%20or%20Erode%20Expertise%20Evidence%20from%20a%20Three-Month%20Field%20Experiment%20in%20Patent%20Drafting.pdf) |
| Alakmeh et al., "Grasping AI Reliance in Program Comprehension and Coding through the AIRELI Persona Taxonomy" (ICPC 2026) | Comprehension by style of AI reliance. | [University of Southampton repository](https://eprints.soton.ac.uk/510998/) |
| Barcaui, "ChatGPT as a cognitive crutch" | Randomized trial with a surprise test after 45 days, a rare delayed measure. | [Publisher page](https://www.sciencedirect.com/science/article/pii/S2590291125010186) |
| Bassner et al., "Less stress, better scores, same learning" | Randomized trial in introductory programming with a supervised test. | [TUM record](https://portal.fis.tum.de/en/publications/less-stress-better-scores-same-learning-the-dissociation-of-perfo/) |
| Kreijkes et al., "Effects of LLM Use and Note-Taking On Reading Comprehension and Memory" | Direct test of reading with an LLM, with a delayed test. | [Microsoft Research page](https://www.microsoft.com/en-us/research/?p=1143413) |
| Melumad and Yun, "Experimental evidence of the effects of large language models versus web search on depth of learning" | Effect sizes for reading summaries. | [PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC12560091/) |
