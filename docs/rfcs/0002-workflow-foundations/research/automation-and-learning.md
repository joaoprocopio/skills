# Does delegating reading and writing cost the person the learning?

It can, but the cost is not inevitable. The loss is clearest right after a task, when an AI wrote the code or gave the answers. It does not show up in every study: pooled programming exams, and several experiments with students, find no average loss. One of those experiments compared unrestricted ChatGPT, a hint-only tutor, and no AI in a programming course. It tested students the same day, excluded 177 of 452 from the analysis, and could have missed a small loss. People who choose to ask for explanations tend to keep more of the learning, but that pattern is mostly a correlation.

- **For the premise**: the closest study gave 54 computer science students either a coding agent or a chatbot that left the writing to them. The agent group understood its own code much less (d = 0.9). A study of 52 developers who learned a new library found a similar cost (d = 0.74). Both tested people on the same day. One trial reports a loss after 45 days (d = 0.68), but the AI group reported about half the study time, 35 of 120 students missed the test, and several of the paper's reported numbers do not match each other.
- **Against the premise**: in a three-month trial with 133 patent lawyers, those who had an AI drafting tool did better afterward on a task without it (0.32 SD). The whole gain went to senior lawyers, only 91 people finished, and the average gain is fragile. Short experiments on writing and on studying a new topic also found gains a day later (clear) and a week later (smaller, and not significant at 5%).
- **What changes the result**: whether the person asks for answers or for explanations, how much they already know, and whether the output works as an example to learn from. Only some of the evidence for these conditions is causal.
- **What nobody has measured**: no study found here tests, over months, what experienced engineers still understand and can do after they delegate to coding agents.

Research for [Automation and learning](https://github.com/joaoprocopio/skills/issues/14), done on 2026-12-19 and updated on 2026-12-22.

## What Hickey claims

In ["'AI' is Not a Tool"](https://gist.github.com/richhickey/a2e19ef3f6f69ca0cca617a8a0da2268) (full text read), Rich Hickey makes an argument from definitions and experience. He cites no studies. His claims separate into four:

1. A tool is something a person wields, with control, feedback, and continuous direction. That effort builds expertise and teaches the person about the task and the world.
2. An LLM is automation: the person makes a request, and it acts alone. What the person learns is how to game the current version of the automaton, and an update makes that obsolete.
3. A person who delegates reading misses "Pretty much everything". His list includes learning to write and to build an argument, noticing things, feeding the background mind, judging which authors to trust, catching jokes and nuance, and learning how to think.
4. An LLM is automation with which a person avoids writing code, not a tool for writing it.

The [design doc](https://github.com/joaoprocopio/skills/issues/5) says that the cost, according to him, is losing the learning that comes from doing. That is a fair inference from claim 1, with three differences:

- His longest list of losses is about **reading**, not doing.
- He says that people still learn something, but about the automaton instead of the world, and that this knowledge does not last.
- He does not discuss a person who asks the LLM to explain, or who studies its output. The evidence below differs most on that case.

The doc's lead on this ticket goes further than he does when it says that delegation "prevents" learning. He does not claim that skills a person already has will decay, either. That is a separate question, covered under [Skills the person already has](#skills-the-person-already-has).

## Evidence table

**Direction** is the result for the premise: "for" means that delegation cost learning. **Transfer** rates how well the study applies to a working engineer who delegates to coding agents. The rating is this document's judgment. It counts four features: professional participants, work like programming (code, or drafting of similar complexity), an AI that does the work rather than assists, and an unassisted measure after weeks or more.

- **High**: all four. No study reaches this.
- **Medium**: at least two, one of which is work like programming.
- **Low**: anything else, a sample of children, or a serious design problem.

All effects are measured without AI unless the row says otherwise. A positive d or SD favours the AI group.

| Study | Design and sample | Measured | Result | Direction | Transfer | Read |
| --- | --- | --- | --- | --- | --- | --- |
| [Balepur et al. 2026](https://arxiv.org/pdf/2607.26375) | Randomized, 54 CS students, agent against a chatbot that gives only short generic snippets | Questions on their own code, then extending it | Comprehension d = -0.9 (p < 0.002). Extension: no significant difference (p = 0.45) | For | Medium | Main text |
| [Shen and Tamkin 2026](https://arxiv.org/pdf/2601.20245) | Randomized, 52 developers, new Python library, chat assistant | Quiz right after the task | d = -0.74, p = 0.01 | For | Medium | Full text |
| [Oertel et al. 2026](https://arxiv.org/pdf/2611.24216) | Crossover, 35 students, academics, and developers | Finding bugs injected in their own, generated, and unseen code | 80% of bugs found in generated code, 88.5% in own code, 66.9% in unseen code | For, small | Medium | Main text |
| [Sankaranarayanan 2026](https://arxiv.org/pdf/2602.20206) | Randomized, 78 novices, Cursor with or without a forced explanation, or no AI | Fixing a bug injected in their own app, right after | Fixed by 23% (AI), 62% (AI plus explanation), 69% (no AI) | For, with a remedy | Low, see reservations | Main text |
| [Qiao et al. 2025](https://arxiv.org/pdf/2511.02922) | Within-subject, 15 graduate students, Copilot on a legacy codebase | Comprehension questions | 7.27 of 15 with Copilot, 7.86 without, p = 0.59 | Null | Medium | Methods and main results |
| [Kazemitabaar et al. 2023](https://arxiv.org/pdf/2302.07427) | Randomized in matched pairs, 69 novices aged 10 to 17 (21 more dropped out), 10 sessions, Codex | Writing and changing code, one week later | d = 0.28 and 0.41, not significant | Null | Low | Results and limits |
| [Bassner et al. 2026](https://doi.org/10.1016/j.caeai.2025.100537) | Randomized, 452 students in an introductory programming course (275 analyzed), one 90-minute exercise. ChatGPT, a hint-only tutor, or no AI | Six knowledge questions before and after, and three code-gap questions after | Gain against no AI: -0.01 SD with ChatGPT, -0.08 SD with the tutor (interaction p = 0.77). Code gaps: no significant difference (p = 0.14) | Null | Low | Full text |
| [Lehmann et al. 2025](https://arxiv.org/pdf/2409.09047) | Two lab experiments with novices (107 and 69), and field data on 113 students | Unassisted coding test, and later homework grades | Lab: no overall effect. Field: later grades fall with use | Mixed | Low | Main text |
| [Maier et al. 2026](https://arxiv.org/pdf/2605.04779) | Meta-analysis, 10 programming-education studies, 1,069 learners | Exams | g = -0.06 (CI -0.36 to 0.24) in the 7 studies without AI in the exam, 0.76 in the 3 with it | Null | Low | Main text |
| [Wiles et al.](http://www.emmawiles.com/storage/reskill.pdf) (undated preprint, experiment in 2024) | Randomized, consultants without data science skills: 986 assigned, 573 started, 487 analyzed. ChatGPT on coding, statistics, and prediction tasks | Five technical questions, right after | Assisted coding scores 49 points higher. Unassisted answers: no significant difference (joint p = 0.53) | Null | Medium | Main text |
| [Autor et al. 2026](https://economics.mit.edu/sites/default/files/2026-10/Does%20AI%20Assistance%20Enhance%20or%20Erode%20Expertise%20Evidence%20from%20a%20Three-Month%20Field%20Experiment%20in%20Patent%20Drafting.pdf) | Randomized, 133 patent lawyers (91 finished), three months on the job | Marking up a flawed patent draft | 0.32 SD overall (p = 0.04), 0.45 SD for seniors (p = 0.02), -0.03 SD for juniors (p = 0.89) | Against for seniors, null for juniors | Medium | Main text |
| [Brynjolfsson et al. 2024](https://arxiv.org/pdf/2304.11771) | Staggered rollout, 5,172 support agents (1,636 with AI) | Chat time during AI outages | Faster than before the AI, mostly after months of exposure. No gain for agents who often ignored the suggestions | Against | Low | Abstract and learning section |
| [Contractor and Reyes 2026](https://arxiv.org/pdf/2607.08849) | Randomized, 211 undergraduates, unfamiliar technical topic | Test and essay, one week later | 0.21 SD (p = 0.07) and 0.24 SD (p = 0.08) | Against | Low | Main text |
| [Lira et al. 2026](https://arxiv.org/pdf/2502.02880) | Three randomized experiments (2,238, 2,997, and 2,003 adults), cover letters | Writing a new letter, some one day later | d = 0.38 against practice alone, 0.41 a day later | Against | Low | Main text |
| [Kestin et al. 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12179260/) | Randomized crossover, 194 college physics students, designed AI tutor against active-learning class | Test right after the lesson | Effect of at least 0.63 SD, in less time | Against | Low | Methods and main results |
| [Cruces et al. 2026](https://arxiv.org/pdf/2608.04198) | Randomized, 1,174 adults, one business problem | Questions on the same problem, right after | 0.17 SD for less educated people (p < 0.05), 0.07 SD for more educated (not significant) | Against, small | Low | Main results |
| [Bastani et al. 2025](https://hamsabastani.github.io/education_llm.pdf) | Randomized by classroom, nearly 1,000 high school students, maths | Exam right after practice | -17% with plain GPT-4, about zero with a hint-only tutor | For, with a remedy | Low | Main text |
| [Liu et al. 2026](https://arxiv.org/pdf/2604.04721) | Three randomized experiments, 1,222 adults (1,058 analyzed), fractions and reading | Next problems, right after | d = -0.45 (inflated by uneven exclusions), -0.20, and -0.42 | For | Low | Main text |
| [Strömberg et al. 2026](https://conference.nber.org/conf_papers/f240545.pdf) | Difference-in-differences, 26,811 secondary students, 30 months | Closed-book and entrance exams | Monthly exams -20% after six months. Entrance exams -18% and -24% after two years of use, about -5% to -7% across all users | For | Low | Introduction, identification, and entrance-exam results |
| [Melumad and Yun 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12560091/) | Seven experiments, 10,462 people, LLM summary against web links | Advice they then wrote, and how much they felt they learned. No knowledge test | With the same facts in both groups: 64.5 words against 74.2, and 4.0 facts cited against 4.6 | For | Low | Experiments 1 to 4 |
| [Barcaui 2025](https://doi.org/10.1016/j.ssaho.2025.102287) | Randomized, 120 business undergraduates (85 tested), two weeks to prepare a talk on an AI topic, with or without ChatGPT | Surprise test about 45 days later | 57.5% correct against 68.5%, d = -0.68 (CI -1.12 to -0.24). The AI group reported 3.2 hours of study, against 5.8 | For, see reservations | Low | Full text, without the supplement |
| [Kreijkes et al. 2025](https://www.microsoft.com/en-us/research/?p=1143413) | Randomized, 405 students aged 14 and 15, history passages, LLM against note-taking or both | Comprehension and retention, three days later | LLM alone did worse than note-taking, with or without the LLM | For | Low | Abstract |
| [Kosmyna et al. 2025](https://arxiv.org/pdf/2506.08872) | 54 people, essays with an LLM, search, or nothing, plus EEG | Quoting their own essay | First session: 15 of 18 LLM users failed, against 2 of 18 in each other group. Second session, when they expected the question: 4 of 18 against 2 of 18 | For | Low | Abstract, quoting results, and limits |
| [Casner et al. 2014](https://gwern.net/doc/technology/2014-casner.pdf) | 16 airline pilots in a simulator, no control group | Flying with automation off | Hand skills mostly intact, cognitive skills worse | For, by type of skill | Low | Full text |
| [Budzyń et al. 2025](https://pubmed.ncbi.nlm.nih.gov/40816301/) | Retrospective before and after, 1,443 colonoscopies without AI | Detection of adenomas | 28.4% before AI exposure, 22.4% after | For | Low | Abstract |
| [Pedersen et al. 2026](https://pmc.ncbi.nlm.nih.gov/articles/PMC13552228/) | Prospective, 13 endoscopists, 5,013 colonoscopies | Detection of polyps after AI was removed | No significant change (inexperienced doctors: odds ratio 1.03, CI 0.79 to 1.34) | Null | Low | Methods and main results |

Medium does not mean strong. Balepur tested an agent on programming, but with students, in one session. Shen and Tamkin tested programming with working developers, but with a chat and an immediate quiz. Oertel mixes professionals with students, and also used a chat. Qiao used Copilot on an existing codebase, with 15 students. Wiles tested professionals on code, but not engineers, and right after the task. Autor tested professionals after three months, on patent drafting rather than code.

## Programming

### Evidence for the premise

**Agents and understanding of one's own code.** In Balepur et al., the agent group completed the first task better (d = 1.4) and faster. It then scored lower on questions about its own code. The clear gap was in recall (d = 1.3). The gap in reasoning about the code was smaller and not significant overall (d = 0.5, p = 0.08): large for the purpose of a piece of code (d = 0.8), and absent for predicting the effect of a change. When both groups extended their code with only the restricted chatbot, results were similar. The authors' regression suggests a trade: the agent left better code to build on, but less understanding. They call that analysis exploratory. The comparison group also used AI, so the study tests who writes the code, not AI against no AI.

**Learning something new.** Shen and Tamkin gave professional and freelance developers up to 35 minutes with an unfamiliar library. The AI group scored 4.15 points lower on a 27-point quiz and was not significantly faster. The largest gap was in debugging, and the control group had met more errors along the way. Those breakdowns are exploratory. The control group scored higher at every level of coding experience, but only four people had one to three years. The assistant was a chat with GPT-4o, not an agent. The authors expect agents to be worse, and did not test it. The authors belong to Anthropic and its fellows program.

**The size of the gap on small tasks.** In Oertel et al., people found a bug in their own code in 32.5 seconds, in generated code in 41.6, and in unseen code in 87.2 (model estimates, p = 0.043 for own against generated). The share of bugs found points the same way, but the paper does not test that difference. So people who prompted and integrated the code knew it better than a stranger would, and less well than an author. Programming took 14.5 minutes with the LLM and 24.7 without it. The tasks were single methods. The authors say that the test may measure recall as much as comprehension.

### Evidence against the premise

- **Pooled exam results show no reliable loss.** Maier et al. find an effect near zero in the seven studies whose exam forbids AI. The interval is wide enough to hide a moderate loss or gain. The studies cover students, not professionals, and six of the ten are quasi-experiments.
- **A supervised same-day test detected no loss.** In Bassner et al., students with ChatGPT scored 72% on the exercise, those with a hint-only tutor 58%, and those without AI 30%. All three groups then gained about the same on a knowledge test: 0.83, 0.71, and 0.85 points out of 6. See [the reservations](#how-much-the-bassner-null-shows).
- **Professionals showed no less knowledge, and no more.** In Wiles et al., consultants with ChatGPT did far better on unfamiliar data science tasks, then answered technical questions about as well as those who had worked without it. Five questions are a coarse test. Among people who had done the related task, one question went clearly against the AI group (15 points lower) and another favoured it (8 points).
- **Novices with a code generator held their ground.** In Kazemitabaar et al., they did as well on manual tests, and among those with higher pre-test scores, the AI group did better on several measures a week later. The AI group also made more errors when writing code in that later test (d = 0.51). The design alternated each AI-assisted task with a manual change to the code, so this was not pure delegation.
- **A legacy codebase showed no measurable drop.** Qiao et al. found similar comprehension with and without Copilot. With 15 people, the study could miss a real effect. Everyone worked without Copilot first, so practice may have hidden a loss.

### How much the Bassner null shows

The study could detect a moderate loss on its own test, but not a small or later one. The paper reports no confidence intervals and no power calculation. The 95% intervals and the detection limit here are this document's approximations, not the authors' results. They come from the published means, SDs, and F statistic for the change over time, and assume that gains vary equally in all three groups.

- **What it excludes.** Against no AI, the gain differs by -0.02 points with ChatGPT (CI -0.43 to 0.39) and by -0.14 with the tutor (CI -0.55 to 0.27). In SDs of the control group's first test, that is -0.01 (CI -0.23 to 0.21) and -0.08 (CI -0.29 to 0.14). With ChatGPT, a loss of more than about half of the control group's gain is therefore unlikely. The smallest difference that the design would detect 80% of the time is about 0.3 SD.
- **What the test measures.** The same six multiple-choice questions came before and after the exercise, in one session. Three more questions, asked only afterward, had students choose the code that fills a gap. On those, the estimates lean toward AI: d = 0.20 with ChatGPT (CI -0.09 to 0.49) and 0.28 with the tutor (CI 0.00 to 0.57). No test after the exercise asked students to write code, and nobody was tested on a later day. The authors say that the measures may be too coarse for subtle effects.
- **Who is missing.** The authors removed 177 of 452 students: 48 for inconsistent timing, 40 outside the study window, 26 for failed attention checks, 22 for the chat-history requirement, 20 for demographic data, 17 for exercise duration, and 4 who opted out. The rules removed 43% of the ChatGPT group, 39% of the tutor group, and 35% of the control group. That difference is not significant (recomputed p = 0.39). The chat-history rule applied only to the AI groups and depends on behaviour after assignment, so the result describes students who used the AI, not everyone who was offered it. The paper does not compare the removed students with the rest, and names selection bias as a possible threat.

## Reading and writing outside code

**The student experiments lean against the premise on average.** Contractor and Reyes pool 14 other randomized experiments that gave students AI and then tested them without it. The mean effect is a gain of 0.19 SD (CI 0.08 to 0.29). The pool includes tutors designed to teach, and excludes professionals, so it shows that AI help can teach, not that full delegation does. It also includes Bastani, Kazemitabaar 2023, Lehmann, and Bassner, so it is not independent of those rows.

**Reading supports the premise in part.** In Melumad and Yun, people who read an LLM summary wrote shorter, less original advice than people who browsed links, even with the same facts. They also felt that they had learned less. None of the experiments read here tested knowledge directly. In Kreijkes et al. (abstract), students who used only an LLM remembered and understood less three days later than students who took notes. The comparison is with note-taking, not with plain reading. Liu et al. (experiment 3) found lower scores on later reading questions after AI help. In the opposite direction, Contractor and Reyes found that students with AI moved time from writing to reading and searching, and tested better. Their first-session result (0.28 SD) is partly inflated by rule-breaking, which the authors put at 17% to 22% of it. None of these studies tests most of Hickey's list, such as judging authors, or feeding later ideas.

**Writing has the strongest counterexample.** In Lira et al., people had a lesson on writing principles, then practised with or without an AI that rewrote their text. The AI group made less effort and wrote better later without it. It also beat a group that got feedback from human editors (d = 0.20). People who only looked at an AI example, and wrote nothing, improved as much (d = 0.37 against practice alone). So a good example can teach more than a short unaided attempt. The authors warn that this may not carry over to programming, where the final answer often hides the process. The paper is marked as not peer reviewed.

**Older memory research supports both sides.** A meta-analysis of 86 studies finds that people remember what they generate better than what they read, by 0.40 SD ([Bertsch et al. 2007](https://pubmed.ncbi.nlm.nih.gov/17645161/), abstract). This compares producing with reading, so it supports writing, and it does not show that reading a summary is worse than reading the source. [Grinschgl et al. 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8358584/) (abstract, experiment 3, and discussion read) ran three experiments with 172 students each on copying patterns. Offloading sped up the task and weakened memory. People who were forced to offload, but knew a memory test was coming, recovered most of the loss: nearly all of it for where each object went, less for which objects they had seen.

**The randomized trial with the longest delay reports numbers that do not match each other.** In Barcaui, business students had two weeks to prepare a 10-minute talk for 8 to 10 peers on one assigned AI topic. One group could use ChatGPT without training. The other used course notes, library databases, textbooks, and web search, and was told not to use AI. Nobody monitored that rule. About 45 days later, 85 of the 120 students took a surprise, proctored test of 20 multiple-choice questions, scored from 0 to 10. The AI group averaged 5.75 and the control group 6.85.

- **Dropout was even, but large.** 17 of 60 left the AI group and 18 of 60 left the control group. The paper gives no reasons. It says that those who left were similar in age, gender, and initial knowledge, but shows no initial knowledge scores. It mentions sensitivity analyses for missing data, but the main text does not report their results.
- **Time on task is a rival explanation.** By their own report, the AI group studied 45% less. The paper says that the loss remains after adjusting for time (0.65 points, F = 7.89, p = 0.006). That F matches the paper's confidence interval for the difference (0.19 to 1.11), but not its other reported values. In a standard analysis of covariance, the standard errors of the two adjusted means (0.24 and 0.23) allow an F of at most about 3.8 (p = 0.05). The reported means, SDs, and adjusted difference give about 1.5 (p = 0.23). So whether a loss remains at equal study time is unclear.
- **The test does not show forgetting.** There was no test right after the study period, and the forgetting curves assume 100% on the first day. The AI group may have learned less at the start. The test covered all topics evenly. In one place the paper says that each student was assigned one topic, and in another that everyone studied the full set, so it is unclear how much of the test each student had studied.
- **Some published numbers do not match the reported values.** The main t-test and effect size can be reproduced from the means and SDs. The t-test for study time cannot: the reported means and SDs give 10.9, not 4.92. Rounding, unequal variances, or reading the SDs as standard errors does not explain the gap, though both values show a clear difference in study time.
- **Two figures do not match the text.** The bars of the score histogram (Fig. 4) add up to about 39 students, not 85, and its legend shows no AI student above 5, although the text says that 51% scored 6 or more. The scatter plot (Fig. 6) says that it includes all 85 participants, but it draws 93 points. They average about 7.2, above the mean of either group. The figures may not plot the analyzed scores. The data are not public, so this document cannot tell which numbers are right.

**The largest estimate needs the most caution.** Strömberg et al. followed students for up to 30 months, far longer than the experiments. The full drop in entrance exams took about two years to appear, and the average drop across all users was much smaller (about 5% to 7%). Students chose whether to adopt AI, and reported the month afterward in a survey. Scores moved in parallel before adoption on monthly exams, but the authors could not check that for entrance exams.

The reported effects (1.3 to 1.5 SD) are very large for education. The authors say that averaging across subjects shrinks the SD, and that the effects are about half as large on the usual scale. The losses sit with the 81% of users whose fast, high-scoring homework suggests outsourcing. Users who kept spending normal time on homework lost little. Homework exists only to teach, so the result may not carry over to paid work.

## Skills the person already has

Losing a skill is different from failing to gain one. The evidence on loss is thinner, and comes from outside software.

- **Disuse erodes skill.** A meta-analysis of 457 reports estimates that half of the initial gain is lost after about 6.5 months without use for accuracy, and 13 months for speed ([Tatel and Ackerman 2025](https://pubmed.ncbi.nlm.nih.gov/40455501/), abstract). It covers procedural skills with a motor component, and complete disuse. Programming with an agent is neither.
- **The kind of skill matters.** Casner et al. found that pilots kept scanning and control skills, and had more trouble with navigation and with diagnosing failures. Pilots whose minds wandered more made more navigation errors (r = 0.56). The authors suggest that active monitoring protects the skill. The study cannot show cause: it has 16 pilots, one measurement, and no group without automation. [Ebbatson et al. 2010](https://pubmed.ncbi.nlm.nih.gov/20099179/) (abstract) also link very recent practice to manual control.
- **Medicine disagrees with itself.** Budzyń et al. report a six-point drop after three months of exposure to AI. Pedersen et al. followed a similar question prospectively and found no clear loss or gain. The first is retrospective and cannot rule out other changes over time. The second has only 13 doctors, and six of them detected less after the AI was removed.
- **Use at work can also teach.** In Autor et al., senior lawyers showed better unassisted judgment after three months of AI-assisted drafting, while juniors did not gain on average and had more poor scores. In Brynjolfsson et al., support agents worked faster during AI outages than before the AI arrived. The authors call those estimates noisy, and outages are not random. Their table also shows that chats were already getting shorter before adoption, which weakens the causal reading. Chat time is speed, not understanding. Both tools suggested text that the person still reviewed or sent.

**Reservations about the patent trial.** Autor et al. is the strongest evidence against the premise in professionals, and it has limits that the authors report:

- Google paid for the trial, ran it, and built the tool. Six of the seven authors work there.
- Only 91 of 133 lawyers finished the test. Dropout was similar in both groups.
- The trial had no skill test at the start, so it compares groups and does not measure growth.
- Nobody could enforce the ban on AI in the final test. Without 15 submissions that looked suspicious, the average gain is 0.25 SD and not significant (p = 0.14). The senior gain is 0.39 SD (p = 0.06).
- Without one firm of six senior lawyers, the average gain is 0.22 SD and not significant.
- The test was marking up a draft, not writing one. It does not show whether the lawyers draft better alone.

## What changes the effect

| Condition | Evidence | Causal? |
| --- | --- | --- |
| Asking for explanations instead of answers | Shen and Tamkin: delegating patterns averaged under 40% on the quiz, and explanation patterns 65% or more. Lehmann: solution requests predict less understanding of each topic, explanation requests more, and neither changes the overall score. Liu: the loss sits with people who asked for answers. Oertel: heavy reliance with low engagement predicts worse comprehension. Cruces: scores without AI were highest when heavy use came with sustained effort. Contractor: gains tend to last for people who used AI to explain. The few who had it write (9% of AI users) lost their essay gains | Mostly no. People chose how to use the tool, and some groups have two to seven people |
| A tool that withholds the answer | Bastani: a hint-only tutor removed the 17% loss, and did not beat working without AI. Bassner: a hint-only tutor and plain ChatGPT gave similar gains on a programming topic, and neither differed from no AI | Yes: a benefit in high school maths, and none detected in programming. In Bastani, the tutor also had teacher-written solutions |
| Having to explain code before accepting it | Sankaranarayanan: 62% fixed the bug, against 23% without the step, for about 16 more minutes | Randomized, but see the reservations |
| Engagement exercises on generated code | [Kazemitabaar et al. 2024](https://arxiv.org/pdf/2410.08922) (abstract, results, and limits read): predicting values or planning each step did not improve later coding significantly, in studies of 82 and 42 people, and took about 1.8 to 2.7 times as long | Randomized, but the authors say that the first study was too small to detect an effect |
| Reviewing with care | Balepur: the 7 people who reviewed each file understood more than the 6 who auto-accepted (78% against 62%), but still less than people who wrote. They also knew more at the start. Qiao: high scorers went back and forth between writing and viewing 4.7 times as often | No |
| Prior expertise | Autor and Lehmann: people who know more benefit more. Cruces: only less educated people gained significantly, but the two groups did not differ significantly. Balepur: background predicts comprehension in both groups. Bastani, Lira: no clear difference | Mixed. Subgroup results |
| Making delegation easier | Lehmann: copy and paste raised requests for solutions, and lowered understanding at the same amount of progress | Between experiments, exploratory |

Typing generated code by hand, instead of pasting it, made no notable difference in Shen and Tamkin. That fits the idea that thinking matters more than keystrokes, but the groups had nine people each, and people chose their own method.

**Reservations about the explanation gate.** Sankaranarayanan's result is the most direct test of a remedy in code, and it needs independent confirmation:

- It has one author and one session, and the participants were novices.
- The paper reports a chi-square of 13.8. Recomputing it from the published counts (18, 6, and 16 of 26) gives 12.7. The conclusion survives, but the number does not match.
- The group without AI had met only 42% of the requirements, so the bug may not have been an equal regression for everyone.

## Productivity and perception are not learning

**Productivity.** Faster or better output says little about learning. Balepur, Qiao, Oertel, Bastani, Bassner, and Sankaranarayanan all found better or faster assisted work without a matching gain in understanding. The reverse also holds: Shen and Tamkin found a learning cost with no significant speed gain.

**The code itself.** One study suggests that the code itself is not the problem. In [Borg et al.](https://arxiv.org/abs/2507.00788v3) (abstract read), 151 people took part, 95% of them professionals. When new developers extended the code, the authors found no significant difference in time or quality between AI-assisted code and other code. That study does not test what the original authors learned.

**Perception.** Self-reports are an unreliable measure of learning, though not always wrong:

- **Too optimistic**: students in Bastani did not notice that they had learned less. Lehmann found that AI raised perceived learning beyond the actual gain. In Bassner, ChatGPT users felt that they had improved more than tutor users did (d = 0.49), with no significant difference in measured gains.
- **Roughly right**: agent users in Balepur knew that they understood less, and preferred the agent anyway. Ratings in Oertel tracked the measured results.
- **Wrong about speed**: in a randomized trial of 16 experienced open-source developers, they believed that AI had made them 20% faster, and it had made them 19% slower ([METR 2025](https://arxiv.org/pdf/2507.09089), abstract).

The one long study of professional engineers found here is a survey. [Vella and Blincoe 2026](https://arxiv.org/pdf/2605.23135) (abstract and introduction read) matched 95 engineers over six months. By the second survey, 82% reported less time on writing code, and work shifted toward directing and checking AI. It did not test skill.

## Still unknown

- **Long-term effects on engineers.** No study found here removes coding agents after months of use and tests understanding or skill against a control group.
- **Experienced engineers in familiar code.** The programming studies use new tools, small tasks, or codebases that people do not know. Whether an expert loses much by delegating routine work is open.
- **Real agent workflows.** Balepur used one agent and one small website. Parallel agents, long autonomous runs, plans, and pull request review have not been tested for learning.
- **Whether same-day losses last.** The programming studies that found a clear loss tested people right after the task. Barcaui is the only randomized trial here with a delay longer than a week, and it had no immediate test to compare with.
- **Which delegation costs most.** No study compares delegating reading, design, writing, debugging, and review within the same work.
- **Whether remedies work for professionals.** Explanations, quizzes, and decision logs have little or no evidence with experienced engineers. The two programming interventions here disagree, and both tested novices.
- **What is learned instead.** Supervising agents may teach skills that these tests do not measure, such as design judgment. Hickey says that this knowledge expires quickly. No study here tests that.
- **Whether lost detail matters.** Most tests ask for recall or unassisted work. If an agent is always available, some of that loss may be harmless. Debugging and oversight are where it is most likely to matter, and neither has been measured in real incidents.

## How the search stopped

The last two new sources of the first pass changed nothing. [Brender et al. 2026](https://arxiv.org/pdf/2607.03303) (abstract and introduction read) found that a tutor that asks questions beat one that teaches prompting, which repeats the pattern above. Borg et al. measured the code, not its authors. "Main text" in the table means the abstract, methods, main results, and limits, without every appendix. A second pass opened every source again and added Wiles, Cruces, Barcaui, and Kreijkes. They did not change the answer. A third pass read the full text of Barcaui and Bassner, from copies that the owner fetched. It did not change the direction of the answer. It weakened Barcaui as evidence, and showed how large a loss Bassner could have missed. Figures marked as recomputed come from the published summary statistics, not from raw data. Bassner et al. publish their [data and code](https://doi.org/10.5281/zenodo.16905779), which were not reanalyzed. PubMed blocked automated reading, so its abstracts were read through Europe PMC. The search was not a systematic review, and preprints make up most of the evidence on programming.

## Needs the owner

Automated access to the full text of each source below failed, and it was not forced. The list starts with the source most likely to change the answer. Kreijkes and Budzyń are used above only through their abstracts. Bednar and Alakmeh are not used as evidence.

| Source | Why it matters | Where to get it |
| --- | --- | --- |
| Bednar et al., "Artificial Intelligence and Human Legal Reasoning" (2026) | Evidence against the premise: search results say that law students who used AI first did better later without it. Neither the paper nor its summary could be opened. | [SSRN preprint](https://ssrn.com/abstract=6525800), or the [University of Minnesota summary](https://law.umn.edu/magazine/spring-2026/research-insights-ai-and-future-human-legal-reasoning) |
| Kreijkes et al., "Effects of LLM Use and Note-Taking On Reading Comprehension and Memory" (2025) | Direct test of reading with an LLM, with a delayed test. The abstract gives no effect sizes. | [Publisher DOI](https://doi.org/10.1016/j.compedu.2025.105514). The [Microsoft Research page](https://www.microsoft.com/en-us/research/?p=1143413) has no PDF |
| Alakmeh et al., "Grasping AI Reliance in Program Comprehension and Coding through the AIRELI Persona Taxonomy" (ICPC 2026) | Comprehension by style of AI reliance. Oertel et al. say that it has 21 participants and found no major difference between AI and no AI. | [University of Southampton repository](https://eprints.soton.ac.uk/510998/) |
| Budzyń et al., "Endoscopist deskilling risk after exposure to artificial intelligence in colonoscopy" (2025) | The only direct report of skill loss at work after AI. The full text would show how it handles other changes over time. | [PubMed record](https://pubmed.ncbi.nlm.nih.gov/40816301/), with no free version found |
