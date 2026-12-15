# Evidence and Design Status

This skill combines research findings with proposed engineering rules.
No cited study validates this complete code-change workflow or its question count.

## Research

- [Shaw and Nave, Thinking—Fast, Slow, and Artificial](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6097646).
  This preprint has not completed peer review. It studies reliance on AI during reasoning tasks.
  Accuracy rose when the AI was correct and fell when it was wrong; confidence rose even after errors.
  Basis for the human confidence rating. It does not test a PR comprehension gate.
- [Buçinca, Malaya, and Gajos, To Trust or to Think](https://doi.org/10.1145/3449287).
  Experiments support active cognitive forcing over explanation alone in their task. Transfer to software review remains a hypothesis.
  Participants rated the most effective designs least favorably. Basis for fading support, recording skips, and not tuning the process by annoyance alone.
- [Shen and Tamkin, How AI Impacts Skill Formation](https://arxiv.org/abs/2601.20245).
  A randomized study found lower immediate mastery with AI assistance while participants learned an unfamiliar Python library.
  Interaction-pattern findings are observational. The study does not establish long-term skill loss or validate this gate.
  Delegation and iterative AI debugging had low quiz scores; conceptual questions and explanation requests had high scores.
  Basis for watching low-learning interaction patterns.
- [Bastani and colleagues, Generative AI without guardrails can harm learning](https://doi.org/10.1073/pnas.2422633122).
  A field experiment with high school math students found lower scores after unrestricted GPT-4 access was removed.
  A tutor version that gave hints instead of answers largely removed the harm. One school, one subject, short period.
  Basis for the human-approach step and the hint order. Transfer to professional software work remains a hypothesis.
- [Kalyuga, Ayres, Chandler, and Sweller, The Expertise Reversal Effect](https://doi.org/10.1207/S15326985EP3801_4).
  Instructional support that helps novices can reduce learning for people with more prior knowledge.
  Basis for fading support for retained concepts. The research comes from instructional design, not AI-assisted coding.
- [Vasconcelos and colleagues, Explanations Can Reduce Overreliance on AI Systems](https://arxiv.org/abs/2212.06823).
  Explanations reduced overreliance only when they made verification cheaper. The task was a maze, with a simulated AI.
  Basis for giving the human a runnable verification command.
- [Lee and colleagues, The Impact of Generative AI on Critical Thinking](https://doi.org/10.1145/3706598.3713778).
  A survey of 319 knowledge workers. Higher confidence in AI was associated with less critical thinking.
  Higher self-confidence was associated with more. The findings are self-reported and correlational.
- [METR, Early-2025 AI and Experienced Open-Source Developer Productivity](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/).
  A randomized study with 16 developers on their own mature repositories. Tasks with AI took 19% longer.
  Developers still estimated a 20% speedup. Small sample and early-2025 tools.
  Supports the confidence rating: perceived benefit can differ from measured benefit.
- [Prather and colleagues, The Widening Gap](https://arxiv.org/abs/2405.17739).
  A lab study with 21 novice programmers. Students who struggled with AI often believed that they had done better than they had.
  Qualitative study. Supports the confidence rating and the watch for low-learning patterns.
- [Kosmyna and colleagues, Your Brain on ChatGPT](https://arxiv.org/abs/2506.08872).
  Participants who wrote without help first and then used an LLM recalled more than LLM-only participants.
  Preprint, small sample, essay task. Weak support for asking the human's approach first.
- [Roediger and Karpicke, Test-Enhanced Learning](https://doi.org/10.1111/j.1467-9280.2006.01693.x).
  Retrieval practice improved delayed retention in learning experiments. This does not prove that PR quizzes prevent production defects.
- [Gosline and colleagues, Nudge Users to Catch Generative AI Errors](https://sloanreview.mit.edu/article/nudge-users-to-catch-generative-ai-errors/).
  The authors describe an Accenture field experiment with review support for generated text.
  The accessible article reports improved accuracy without a significant task-time increase.
  The accessible text does not provide full methods or effect estimates.
- [Kazemitabaar and colleagues, Cognitive Engagement Techniques with AI-Generated Code](https://arxiv.org/abs/2410.08922).
  Two studies with students (N=82, then N=42) compared seven engagement techniques.
  No technique beat the baseline on transfer without AI after correction for multiple tests; Lead-and-Reveal came closest in study 1 (p = .058).
  In study 2, Lead-and-Reveal, where learners state each step before seeing its code, aligned perceived with actual ability without more task load.
  Basis for lead-and-reveal in deep checks, mainly for calibration.
- [Ghosh, Sarkar, Lindley, and Poelitz, Cognitive Forcing Functions for Execution Plans](https://arxiv.org/abs/2601.18033).
  Asking about a plan's assumptions reduced overreliance most, without added cognitive load. The domain is AI-assisted writing.
  Basis for the assumption question in the light check.
- [Drosos, Sarkar, Xu, and Toronto, Provocations Help Restore Critical Thinking](https://arxiv.org/abs/2501.17247).
  Short critiques of an AI suggestion, with alternatives, prompted critical thinking (N=24, shortlisting tasks).
  Urgency, importance, expertise, and actionability shaped acceptance. Basis for the single self-critique of the plan.
- [Colombatto, Rintel, and Tankelevitch, Metacognition and Confidence Dynamics in Advice Taking from Generative AI](https://arxiv.org/abs/2510.26508).
  Exposure to AI advice raised later confidence in the AI and in oneself (N=200 and N=300, event planning).
  Basis for asking questions and the approach rating before the AI shows a plan.
- [Lehmann, Cornelius, and Sting, AI Meets the Classroom](https://arxiv.org/abs/2409.09047).
  Pre-registered experiments found that using an LLM as a substitute reduced understanding and using it as a complement improved it.
  LLM use widened the gap between learners with low and high prior knowledge. Basis for the unfamiliar-concept pattern and for more support at low prior knowledge.
- [Zi and colleagues, Beginners Struggle to Understand LLM-Generated Code](https://arxiv.org/abs/2504.19037).
  32 CS1 students judged LLM-generated code correctly in 32.5% of tasks; automation bias was a main cause.
  Basis for prediction questions instead of "do you understand this?". The sample is novices only.
- [Sankaranarayanan, Mitigating Epistemic Debt with Metacognitive Scripts](https://arxiv.org/abs/2602.20206).
  Preprint, single author, crowdworkers (N=78). An explanation gate before integrating AI code reduced failure when AI was removed: 39% against 77%.
  Supports the handoff check and the question about working without AI.
- [Catalan and colleagues, Cognitive Engagement with Agentic Coding Assistants](https://arxiv.org/abs/2603.14225).
  Workshop paper. Engineers' engagement declined as agentic tasks progressed. Supports a handoff check at the end of work, not only at the start.
- [Swaroop, Buçinca, Gajos, and Doshi-Velez, Personalising AI Assistance Based on Overreliance Rate](https://par.nsf.gov/biblio/10651180).
  A few probe questions classified overreliance, and personalized assistance improved joint performance.
  Supports varying depth by evidence rather than applying one fixed depth.
- [Akgun and Toker, Struggle First, Prompt Later](https://arxiv.org/abs/2504.10249).
  Attempting before AI help improved learning on complex tasks; the benefit was weak on routine ones.
  Supports the human-approach step only for deep checks with a learning goal.
- [METR, Uplift Update](https://metr.org/blog/2026-02-24-uplift-update/).
  A follow-up with 57 developers. METR calls its speed estimates weak evidence because many developers withheld tasks they did not want to do without AI.
  Reluctance to work without AI can itself indicate dependence. It does not measure skill.

## Interruption and Habituation

- [Yang and colleagues, Testing (Quizzing) Boosts Classroom Learning](https://doi.org/10.1037/bul0000309).
  Meta-analysis: one quiz already gave g=0.44; repeated testing reached about g=0.64. Corrective feedback added substantially.
  Basis for one light question with feedback as the default. Classroom learning, not code review.
- [Vance and colleagues, Tuning Out Security Warnings](https://aisel.aisnet.org/misq/vol42/iss2/3).
  Attention to repeated warnings dropped within a workweek and recovered partly between days. Warnings that varied in form habituated less.
  Basis for rotating question forms.
- [Ancker and colleagues, Effects of Workload, Work Complexity, and Repeated Alerts on Alert Fatigue](https://doi.org/10.1186/s12911-017-0430-8).
  Clinicians accepted fewer alerts as repeated alerts increased; workload alone had no effect.
  Basis for not repeating a question after a skip.
- [Adamczyk and Bailey, If Not Now, When?](https://doi.org/10.1145/985692.985727).
  Interruptions at coarse task boundaries caused less annoyance and frustration than interruptions at the worst moments.
  Basis for asking only before code changes and before handoff, and at most once per low-learning pattern.
- [Nahum-Shani and colleagues, Just-in-Time Adaptive Interventions](https://doi.org/10.1007/s12160-016-9830-8).
  The framework uses decision points, tailoring variables, and decision rules, and includes giving no intervention.
  Basis for explicit depth triggers and the light default.
- [Horvitz, Principles of Mixed-Initiative User Interfaces](https://doi.org/10.1145/302979.303030).
  Interrupt when expected value exceeds cost, and do less when uncertain. Basis for stakes and novelty triggers.
- [Jachimowicz, Duncan, Weber, and Johnson, When and Why Defaults Influence Decisions](https://doi.org/10.1017/bpp.2018.43).
  Meta-analysis: defaults had a medium average effect with wide variation. Basis for keeping the skill on by default.
  [Maier and colleagues](https://doi.org/10.1073/pnas.2200300119) found the bias-corrected evidence for this class of nudge undecided, so the default is not the only mechanism.
- [Bryan, Karlan, and Nelson, Commitment Devices](https://doi.org/10.1146/annurev.economics.102308.124324) and [Dai, Milkman, and Riis, The Fresh Start Effect](https://doi.org/10.1287/mnsc.2014.1901).
  Basis for the weekly intensity question and for the small cost of lowering intensity. Evidence for self-imposed deadlines is mixed.
- [Buçinca, Swaroop, Paluch, Murphy, and Gajos, Towards Optimizing Human-Centric Objectives in AI-Assisted Decision-Making](https://arxiv.org/abs/2403.05911).
  Adaptive support policies improved accuracy; improving learning was harder and worked only in some cases.
  Adaptive depth remains a hypothesis for learning.

## Practice Reports

- [mmarseglia/cognitive-surrender, general prompts](https://github.com/mmarseglia/cognitive-surrender/blob/main/prompts/README.md).
  Basis for challenging weak premises, stating uncertainty, and keeping human and AI contributions distinct.
- [mmarseglia/cognitive-surrender, coding prompt](https://github.com/mmarseglia/cognitive-surrender/blob/main/prompts/coding.md).
  Basis for checking designs before coding, labeling uncertain claims, and reporting assumptions, omitted tests, and uncovered cases.
  The November 2026 revision adds reporting what passing tests prove and leave unchecked. Basis for the work ledger.
  Our skill adds human understanding checks before code changes and before handoff or any PR, including drafts.
  These checks are our design extension, not an upstream requirement or an experimentally validated protocol.
- [Addy Osmani, Cognitive Surrender](https://addyosmani.com/blog/cognitive-surrender/).
  Engineering interpretation and suggested habits. Treat these as guidance, not as a controlled PR experiment.
- [Thariq Shihipar, Finding Your Unknowns](https://claude.com/resources/articles/a-field-guide-to-claude-fable-finding-your-unknowns).
  Describes unknowns, implementation notes, explanations, and quizzes before merge. This is a personal practice report.
- [Workday, Overcoming Cognitive Surrender](https://www.workday.com/en-us/perspectives/ai/overcome-ai-cognitive-surrender.html).
  Proposes workflow pauses, including hidden confidence scores. These proposals do not establish efficacy for each mechanism.

## Similar Tools

These are practice reports and open-source designs, not evaluations.

- [lgtm-quiz](https://github.com/JoaoBRBR/lgtm-quiz): quizzes the riskiest diff hunks and drops questions answerable without the code.
  Concept confidence decays over about 60 days; questions about the specific change never fade. Basis for the guessability rule and decay.
- [anti-deskilling](https://github.com/karabelaselias/anti-deskilling): flags a decision once, then respects the answer. Basis for accepting a skip without repeating the question.
- [popquiz-ai](https://github.com/boscofoulsham/popquiz-ai): soft, strict, and off modes; logged skips; weekly pass-rate trend. Basis for the skip log.
- [SocraticReview](https://github.com/zkjoie/SocraticReview): opens review with a ledger of what was done and how it was verified.
- [learning-mode](https://github.com/melsayedx/learning-mode): pauses guided struggle during security issues, data loss, or production incidents.
- [Comprehension Debt: A Quiz Gate](https://explyt.ai/en/blog/comprehension-debt-quiz-gate): scales questions by risk class and asks the author to name the decisions most likely to be wrong.
- [learn](https://github.com/tomlouisklein/learn): notes that harness prompt suggestions can answer the assistant's own questions.

## Proposed Rules

The trivial-change exemption, two checks, three-to-five questions, two-attempt limit, and change record are design choices.
The three-step hint order, the fading levels, and the low-medium-high confidence rating are also design choices.
So are the light and deep depths, the depth triggers, the one-in-four sample, the three-skip escalation, the 60-day retention window, and the weekly intensity question.
Use pilot results to adjust them.
Do not invent a confidence percentage or claim that the assistant can read a person's mental state.
The human's own confidence rating is different: it is self-reported, and it is used only for calibration feedback.
Do not treat a correct explanation of faulty code as evidence that the code meets its requirement.
