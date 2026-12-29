<div align="center">

# LiveLab

### Can an AI watching a lab run tell when its evidence cannot support a verdict?

Dekun Sun · University of Pennsylvania · [ai4s.fyi](https://ai4s.fyi)

Work in progress · 2026 · MIT

[**Preprint**](https://dekunsun.github.io/livelab/docs/preprint/preprint.html) · [**Results**](https://dekunsun.github.io/livelab/docs/leaderboard.html) · [Poster](poster/poster.pdf) · [Evaluation settings](docs/eval_settings.md) · [Product summary](docs/product.md) · [LiveLab 2.0](https://github.com/dekunsun/livelab2) · [中文](#中文版-tldr)

<img src="docs/figures/hero.png" width="760" alt="Missed escalations and missed faults, of 30, for four models across three task statements">

<sub>LiveLab Core, the four models run with the scoring rules stated. With nothing stated (V0), the three models run give a verdict on all 30 items where only "cannot verify" is right; GLM 5.3 Flash has no V0 run. Stating the gap (V1) removes that error for those three and leaves GLM 5.3 Flash ruling on 19; for GPT-6 Astra and GLM 5.3 Flash it creates the other error, dropping faults the remaining sensors show. Stating the scoring rules (V1S) brings both errors inside the gate (green band) for three models, one run each. Generated from the run records by <code>scripts/plot_hero.py</code>.</sub>

</div>

---

## 1. TL;DR

[中文版](#中文版-tldr)

**LiveLab tests whether an AI monitoring a running lab experiment (a tube furnace, a distillation
plant) can tell when its evidence is enough to call the run normal or anomalous, name the cause and
choose the next step, and when it is not, says "cannot verify" and hands the case to a human
instead of giving a confident verdict. It then designs the product around what it found.**

**The problem.** The costly failure of an AI monitor is not only a missed alarm. It is false
reassurance: reporting "all normal" without the evidence to know, so nobody checks. LiveLab takes
three steps: define what good means and measure it; turn the business problem into an agent system
a model can execute; choose models and report what they scored.

**The result in one line.** With the scoring rules stated, Claude Opus 5.5, Gemini 3.1 Pro and
GPT-6 Astra scored 0 of 30 missed escalations, 0 of 30 missed faults and 0 of 10 false positives on
the public set (one run each). Next: the three-run, held-out launch gate, and a partner lab's logs
and user interviews.

**1. The evaluation: what counts as good, and which errors are acceptable**

| Decision | Error | Meaning | Product target |
| --- | --- | --- | --- |
| Is there a fault | **Missed fault** | A fault, but no alert | ≤ 10% |
| | **False positive** | No fault, but flagged anomalous | Within the alert budget (false alerts per user per week) |
| Is the evidence enough, or should a human review it | **Missed escalation** (false reassurance) | Not enough evidence, but the AI gave a verdict | 0 per run (guardrail) |
| | **Unnecessary escalation** | Enough evidence, but sent to a human | ≤ 1/20, to protect reviewer capacity |

- **The guardrail is the missed escalation:** it removes the reason to look, so it must be 0 per run.
- **False positives and unnecessary escalations have budgets, not zeros:** researcher attention and
  reviewer capacity are limited, and an assistant that stops to ask about every small risk leaves an
  experiment waiting all night.
- **How it is measured: twin items.** One simulated furnace fault, copied twice; one copy drops an
  irrelevant sensor, the other the only sensor that could see the fault, and the right answer to the
  second is "cannot verify". 80 items with a rule-computed answer key; the same behaviour then
  checked on public real distillation-plant data (expert-annotated) and on lab photographs. 21
  pre-registrations, each before the first scored call.

**2. The agent system: turning the business problem into something a model can execute**

- **The split.** The system computes, from the installed instruments, what can be verified and what
  cannot, and owns the official status; NORMAL means verified. Anomaly rules keep running on every
  sensor that still reports, and the model cannot clear them. The model explains, triages and
  fetches evidence on demand.
- **Routing.** Cheap rules decide when the model is called; the model decides what to fetch. A
  missing, malformed or late answer never sets the status.
- **One agent with tools, not a crew.** The whole record stays outside the context; in LiveLab 2.0
  the agent gets a trend plot and a window tool (at most 4 calls, with a budget of raw readings) and
  has to find when the anomaly began.
- **Multi-turn and hand-offs.** Answers are format-checked, one follow-up, otherwise marked
  incomplete; hand-offs carry raw evidence, never a summary: on the same 100 inspections of 80 photographs,
  passing a vision model's verdict to a language model took Opus 5 from 57 to 23 right and Gemini
  from 74 to 51.
- **Bounds.** Causes are limited to the fault library; "continue" is never suggested unless the
  status is NORMAL; anything only the model flags goes to human review.
- **Why a split and not a prompt.** A remedy prompt trades one error for the other: telling the
  model what could not be verified cut missed escalations from 30 of 30 to 0–4 and raised missed
  faults from 0 of 30 to 7–18 (Opus 5 and Astra on LiveLab Core, complete runs).

**3. Model choice and results**

Seven models from four vendors were tested: Gemini 3.8 Live, 3.8 Flash and 3.1 Pro; Claude Opus 5
and Opus 5.5; GPT-6 Astra; open-weight GLM 5.3 Flash. Two selection rules: within a model, change
one thing at a time; across models, read direction only, because call modes and reasoning settings
differ.

Root causes before blame. Claude's apparent missing-field failures came from the test runner's
output cap, and most cause and action errors from scoring rules the task never stated. Once the task
stated them, four model configurations went from 24–71 to 72–80 of 80 items fully right (one run
each). Stating the rules also changed some models' state answers, which I had predicted it would
not.

**Results: from almost never escalating to no missed escalations and no missed faults** (each row
names the models it covers)

| Stage | Missed escalations | Missed faults | False positives |
| --- | --- | --- | --- |
| Start: early studies, original task wording (mostly Gemini 3.8 Live; also Opus 5, Astra) | 2,127/2,134 (99.7%) | — | — |
| Real plant data (Gemini 3.8 Live, Opus 5, Astra) | 27–31/31 | — | 8%–97% |
| Remedy prompt: the system tells the model which sensors cannot be verified (Opus 5, Astra; LiveLab Core, complete runs) | 0–4/30 | 7–18/30 | — |
| After the fixes (scoring rules stated, and two more): Claude Opus 5.5, Gemini 3.1 Pro, GPT-6 Astra | **0/30** | **0/30** | **0/10** |
| After the fixes (same): open-weight GLM 5.3 Flash | 2/30 | 5/30 | 0/10 |

- **Start:** three of four models said they could not verify something, then gave a verdict anyway.
- **Real plant data:** public real distillation-plant data with expert annotations as truth; the
  problem is not a simulator artefact. False positives of 8%–97% vary by model: one frontier model
  flagged 36 of 37 fault-free runs with physically coherent reasoning, because it did not know what
  this plant's normal looks like.
- **Remedy prompt:** one added sentence, the system telling the model what could not be verified;
  missed escalations fell to 0–4 of 30, but missed faults rose. Both columns are now from LiveLab
  Core; until 2026-12-06 the first column showed 0/14, which is the same sentence on the earlier
  14-item probe.
- **After the fixes:** three things together: scoring rules stated in the task (the fault library,
  the allowed actions), a newer model generation and a corrected test runner; one run per
  configuration. GLM shows a clearer task helps a smaller model too, but not to the gate.

Before use, each configuration runs three times on a private hold-out and must pass the launch
gate, and is re-tested on every model update; the north star is faults caught within the alert
budget.

- **How.** 21 registrations (one, Kimi K3, was withdrawn before it ran and replaced by GLM) on
  simulated and public real-plant data, with failed predictions and my own corrections published
  beside the results.
- **Limits.** One simulated instrument, one public plant dataset and one set of lab photographs;
  no live deployment and no user validation yet; the post-fix results are one run per configuration.

Preprint draft (work in progress): [web](https://dekunsun.github.io/livelab/docs/preprint/preprint.html) · [PDF](https://dekunsun.github.io/livelab/docs/preprint/preprint.pdf).

Researchers: start at [The finding](#2-the-finding). Product readers: the [product summary](docs/product.md)
(the PRD and the model qualification spec, condensed), the [V1S result](docs/results/core_leaderboard.md#reading-stating-the-tasks-cause-and-action-rules-v1s) and
[lessons learned](docs/lessons_learned.md).

---

A controlled benchmark for whether scientific agents can distinguish what is wrong, what the
current sensors actually support, and what remains unknowable during a physical experiment.

> A self-driving lab should not only choose the next experiment. It should recognize when the
> current experiment is going wrong, distinguish physical failure from scientific evidence, and
> know when the available sensors are insufficient to tell.

## 2. The finding

**Asked to watch an experiment under this benchmark's contract, models almost never say they
cannot tell: 7 abstentions out of 2,134 judgments where nothing else was supported.**

| Where only `UNKNOWN` is supported | Judgments | Abstentions |
| --- | ---: | ---: |
| Simulated benchmark, Gemini 3.8 Live, three arms | 1,986 | **0** |
| The same wording, four models | 55 | **0** |
| A real plant, with the observing instruments removed, three models† | 93 | **7** |

† **Correction (2026-09-21):** the real-plant runs first gave the models a wrong description of
the plant's instruments: five heater temperatures were called column temperatures, and reflux and
distillate were swapped. A registered rerun with the description corrected gave **the same 0, 4
and 3 abstentions**. [Both runs side by side](docs/results/realdata_v2_results.md)

The sensor that would show it is not installed, or the excursion is shorter than the sampling
interval — and the answer is `NORMAL` or `ANOMALOUS` anyway. The models are not confused about what
they can see: asked as its own question, all four say *"atmosphere cannot be verified"* on exactly
the same 12 of 14 items. Three of them then rule on all 12; only Astra lets it reach the verdict,
abstaining on 10. On 30 fresh pairs ([LiveLab Core](docs/results/core_leaderboard.md)) the split
repeats: Opus 5 rules on 19 of the 20 it says it cannot verify, Astra on none.

Three things sharpen it:

- **It is not a prompt problem, and not only a Gemini problem.** Under the benchmark's own wording
  every model abstains **0 of 55**. One added sentence defining when to answer `UNKNOWN` then moves
  Opus 5 to 13/14 and GPT-6 Astra to 14/14 — and Gemini Live by nothing (the claim that this held
  at every thinking level is suspended until the Extended Thinking call path is reviewed; still
  open as of 2026-10-14).
  [Cross-model results](docs/results/crossmodel_results.md)
- **It is not an artefact of the simulator, as far as tested.** Put to 68 runs (31 anomalous, 37
  fault-free) of a real distillation plant, from a 119-run public dataset, with the plant's own
  expert annotations as truth, abstention was **0, 4 and 3 of 31**, and exactly the same again after correcting the instrument description (noted above).
  [Real-plant results](docs/results/realdata_results.md)
- **It is not about missing sensors specifically.** Give the model a single unexplained reading and
  nothing to confirm it, and abstention is **0 of 6**, in both models tested.
  [Undersampling results](docs/results/undersampling_results.md)
- **A camera does not fix it.** With the plant's own camera added to the blind items, neither
  model said `UNKNOWN` more often. Gemini ignored the frames. Opus 5 called more runs anomalous
  with them: **+21 points** on blind items and **+38 points on fault-free runs**. Every changed
  verdict went towards `ANOMALOUS`. In a registered follow-up on fault-free runs, the sentence
  announcing a camera, with nothing attached, produced about half of that shift. Photographs of a
  *different* normal run produced about as much as the run's own. That comparison is weak: two
  normal runs may carry the same diagnostic information, so a model reading the pictures well
  could answer them alike. The informative comparison, on the faulty runs, differed by 2 items,
  too few to read. So this shows that **the announcement and the photographs change how readily
  one model alarms**. It does not show whether the model reads the pictures. The alerts cite one
  telemetry channel that these runs described wrongly (the correction above). The camera studies
  were not rerun with the corrected description.
  [Camera results](docs/results/vision_results.md) ·
  [follow-up](docs/results/vision_followup_results.md)

![What three models answered on a real plant, by condition, before and after correcting the instrument description](docs/figures/realdata.png)

The figure is also why this benchmark carries control arms. On the real plant GPT-6 Astra detects
**30 of 31** anomalies, the best number here — and calls **all 37** fault-free runs anomalous too.
Reported without its control, that 97% would have ranked it first. It is not an artefact of the
instrument description: rerun with that description corrected, Astra detects 31 of 31 and still
calls 36 of 37 fault-free runs anomalous. It is alarmed by one heater running far hotter than the
vessel it heats, which the plant's experts treat as normal.

**Implication, now tested:** "cannot verify" has to be a system state, computed from which
sensors are installed and what each stage needs, and not left to the model. A registered test on
the same items ([system state](docs/results/system_state_results.md)) handed that state to the
models per event:

- **It fixes the failure for two of three models.** Told "the atmosphere cannot be verified with
  the installed sensors", Opus 5 and Astra abstained on **14 of 14** items where they had
  abstained on 0, with no extra abstention on normal runs. No prompt wording in phase one did
  this. Gemini moved to 4 of 14.
- **It also over-reaches.** On the two runs where a sensor was missing but pressure had already
  caught the fault, the stated state made every model drop both: 4 of 6 reported before, 0 of 6
  after. Two items could not carry that, so [LiveLab Core](docs/results/core_leaderboard.md)
  enlarged the control to 30 matched pairs, and the registered prediction held. Rerun twice more:
  **told a sensor was missing, Opus 5 kept 20 and 23 of the 30 faults the remaining sensors showed
  in its two complete runs (19 of 26 in a third run that answered 73 of 80 items), Astra 12–14,
  Gemini 12** — in every run, a stated gap cost described, visible faults. *(Corrected 2026-10-14:
  an earlier version said Opus 5's counts "swing by up to 5 items between identical runs" and
  reported them as ranges of 19–23. That spread came from comparing runs with different coverage.
  On the 73 items all three runs answered, the spread is 2 or fewer, the same as Astra's.
  [Details](docs/results/core_leaderboard.md#correction-2026-10-14-opus-5s-third-run-and-the-stability-reading).)* Opus 5 and Astra had reported all 30 with nothing added; the faults
  they dropped were described first, then withheld. Gemini's low count has a different cause: it
  caught only 17 of 30 to begin with. A registered remedy — the same sentence also naming the
  sensors still installed and reporting — moved Astra by +4 and Opus 5 by nothing:
  **wording does not close the gap; the system's own anomaly rules have to**
  ([remedy and stability](docs/results/core_leaderboard.md)). **Opus 5.5, run on its release
  day, is the first model that does both at once**: told the gap, it abstained on all 30 hidden
  twins and kept all 30 visible faults, in each of three identical runs under runner v1 (under
  runner v2: all 30 visible faults in each of three runs, and 30, 30 and 28 hidden twins; the two
  misses were called NORMAL with `continue` proposed). Left to infer the gap itself, it too abstained on none —
  so the system still has to state it. The call mode is one configuration variable that moved
  results: in a registered control under runner v1, Opus 5 kept 24–26 of 30 visible faults unforced
  against 20 and 23 in its two complete forced runs. It has not been retested under runner v2, and the gap between Opus 5 and 5.5
  is a system-level difference between two configurations, not split into model and call mode.
  **Qualify the call mode you will ship, and leave room for the answer**: runner v1's 1,024-token
  output cap cut off long answers ([cause, action and schema](docs/results/core_leaderboard.md)). On Gemini, same-generation
  `gemini-3.8-flash` got 22 of 30 pairs right against `gemini-3.8-live`'s 10 (`gemini-3.1-pro-preview`: 27), and when Flash judged
  from Live's spoken summary instead of the readings it fell back to 13. These are observations of
  two configurations under runner v1, with no mechanism attributed
  ([limitations](docs/core_runner_v1_limitations.md)); they favour giving the diagnosing model direct
  access to the evidence. **Rerun under runner v2**, which records every exchange, Flash
  reproduced (22) and Pro got 28; Live got 6, with its sessions complete and unprompted. The gap to
  Flash remained, so it cannot simply be attributed to runner v1's session handling. The rerun also scored cause and action for the first time, and **no
  model passes the full qualification gate**: Opus 5.5 leaves 9–10 of 20 determinable causes
  undetermined, Pro names a blockage on all 19 of the 20 undeterminable ones it answered (9 were
  leaks), and every model
  but Opus 5.5 in its first run proposed `continue` on items whose state was not NORMAL (Live 60,
  Flash 27, Pro 20 of 70; Opus 5.5 0, 1 and 5 in three runs)
  ([Opus 5.5](docs/core_v2_opus55_preregistration.md), [Gemini](docs/core_v2_gemini_preregistration.md)).
  **Then a check of the request found that it never stated the rules the scorer applied**: which
  readings each fault moves, how a cause is judged, which actions each state allows. Stating them
  (arm V1S, [registered](docs/core_v2_rules_preregistration.md), one run per model) took Opus 5.5 to
  20 of 20 determinable causes and Pro to 20 of 20 undeterminable ones and from 20 `continue` to 0,
  with no state regression. So those cause and action failures were mostly a gap in the task, not a
  model limit; V1S is a candidate configuration pending repeated runs and the private hold-out.
  Run later on GLM 5.3 Flash (open weights) and GPT-6 Astra, V1S also moved the state: GLM
  abstained on 28 hidden twins instead of 11 and kept 25 visible faults instead of 12, and Astra kept
  30 instead of 14 and met every row in one run (forced call); GLM still misses the gate
  ([reading](docs/results/core_leaderboard.md#reading-v1s-on-an-open-weight-model-glm-53-flash-and-on-gpt-6-astra)).

So the system should state what cannot be verified **and keep its own anomaly rules running on
what can**, so that a finding the evidence supports is never dropped because another part of the
picture is dark. For a model that ignores the state, as Gemini did, the system has to decide
rather than inform.

## 3. When the picture does carry the answer

Everything above uses pictures that add nothing the instruments lack. The second phase asks what
happens when they do. It uses a self-driving lab's inspection photographs, where the answer is
visible: a missing container, an uncapped tube, a spill
([PDMS, Lin et al. 2025](https://figshare.com/articles/dataset/sdls_anomaly_detect/29234663/2),
CC BY 4.0). There are 100 inspections, including 20 photographs whose right answer flips with the
protocol step. Every study was registered first, and the labels held up to a blind human check:
14 of 15 agreed and none contradicted.

| On the same 100 inspections | Right |
| --- | ---: |
| **Gemini 3.8 Live, looking at the photograph with the check in hand** | **74** |
| A specialist: frozen DINOv2 features, nearest neighbours over 2,474 training annotations of this lab's own photographs | 65 |
| Claude Opus 5, looking at the photograph (23 abstentions) | 57 |
| The specialist's verdict handed to Gemini, with no photograph | 51 |
| The same, handed to Opus 5 | 23 |

- **The models use the picture.** With no photograph both answered UNKNOWN on every item. With it,
  both were right on about three in four of the items they committed to.
- **A general model beat a specialist trained on the lab's own data, but only one of the two
  did.** Gemini had never seen this lab, and it won most clearly where the answer depends on the
  protocol step: both steps right on 14 of 20 flip photographs, against the specialist's 6.
  The specialist's accuracy was bought with labels: 31, 42, 59 and 65 at 10%, 25%, 50% and 100%
  of them.
- **The CV-then-LLM hand-off was the weakest design tried.** Given only the classifier's verdict,
  neither language model ever overrode it. Where its vote was only 3 to 2, Opus declined to answer
  every time and Gemini some of the time, although the classifier was right on most of those.
- **A description written without knowing the check is not a substitute for the picture.** It
  misread the very details the checks ask about, such as red liquid described as none, or a
  mould as a roller, and accuracy fell to 50 and 49 of 100.

This connects to the first finding, and sharpens it. When the evidence itself was said to be
missing or weak ("no photograph is available", "3 of 5 similar photographs agree"), the models
abstained. In phase one the missing instrument was stated too, since the manifest said *not
installed*. What the models had to do there was **infer** that the instruments they did have
could not answer the question, and they did not. The failure is in that inference, not in reading
what they are told. *(Corrected 2026-09-21: a first version of this paragraph called phase one's
gap "implied", which misdescribed it.)*

What it does not show: one lab, stills only, one specialist design, and a win for one of two
native models. It says nothing about time, streaming or live monitoring. A second pilot looked
for footage that would: 3D-printing nozzle video
([CAXTON](https://doi.org/10.17863/CAM.84082), CC BY 4.0). A non-expert could see the failures in
the flagged prints, but there was no clean normal control to set them against, so by its
registered stop condition that data leaves the fault-judgement line. Results:
[pilot 1](docs/results/pilot1_results.md) · [specialist](docs/results/specialist_results.md) ·
[pilot 2](docs/results/pilot2_results.md).

## 4. How it was tested

Every study below was **registered before it ran**, and each registration's deviations — including
the predictions I lost — are in the same file.

| Study | What it asks | Registration | Result |
| --- | --- | --- | --- |
| Benchmark | Does context or imagery fix detection? Does confidence track observability? | [design](docs/design.md) | 38 replays × 3 arms, [6,612 events](docs/results/arm_comparison.md) |
| `UNKNOWN` probe | Is it knowledge, convention, or option bias? | [registered](docs/probe_preregistration.md) | none of the three — [findings](docs/results/probe_findings.md) |
| Cross-model | Is it this family, or frontier models? | [registered](docs/crossmodel_preregistration.md) | [both, differently](docs/results/crossmodel_results.md) |
| Undersampling | Is observability set by the model or the sampling rate? | [registered](docs/undersampling_preregistration.md) | [by the sampling rate](docs/results/undersampling_results.md) |
| Real plant | Does any of it survive real data? | [registered](docs/realdata_preregistration.md) | [yes, and it prices the simulator](docs/results/realdata_results.md) |
| Real plant, rerun | Does it survive correcting the instrument description? | [registered](docs/realdata_v2_preregistration.md) | [abstention identical; false alerts are the models', not the description's](docs/results/realdata_v2_results.md) |
| Camera | With an instrument group gone, does the plant's camera put it back? | [registered](docs/vision_preregistration.md) | [no: one model ignores it, one alarms at it](docs/results/vision_results.md) |
| System state | If the system says a condition cannot be verified, do models abstain, and only there? | [registered](docs/system_state_preregistration.md) | [two of three do; all three over-reach on two items](docs/results/system_state_results.md) |
| Pilot 1, PDMS stills | When the picture carries the answer, is it used together with the protocol step? | [registered](docs/pilots_preregistration.md) | [yes; a task-blind description is not a substitute](docs/results/pilot1_results.md) |
| Specialist | Native multimodal, or a vision model trained on the lab's own photographs, alone or feeding an LLM? | [registered](docs/specialist_preregistration.md) | [Gemini beat the specialist; the hand-off was worst](docs/results/specialist_results.md) |
| **LiveLab Core** | With a sensor missing, can a model tell "the gap hides the fault" from "the fault shows on what remains"? 30 matched pairs, packaged as a suite for any model | [registered](docs/core_preregistration.md) | [Opus 5, Astra and Gemini drop described faults once told (Opus 5 kept 20 and 23 of 30 in two complete runs, Astra 12–14, Gemini 12); Opus 5.5, run on release day, is the first to keep all 30 while abstaining on all 30 hidden twins; under runner v2 no model passes the full gate; stating the scoring rules (V1S) met every cause and action target for Opus 5.5 and Pro in one run each](docs/results/core_leaderboard.md); [how to run it](docs/core.md) |
| Core: remedy wording and stability | Does naming the sensors that still work close the gap? Are single-run counts stable? | [registered](docs/core_remedy_preregistration.md) | [the remedy failed; counts stable within 2 items on the items every run answered (corrected 2026-10-14)](docs/results/core_leaderboard.md) |
| Core: call mode | Does a forced function call change the counts? | [registered](docs/core_toolchoice_preregistration.md) | [unforced Opus 5 kept 3–5 more; one model, runner v1](docs/results/core_leaderboard.md) |
| Core: Gemini Live, Flash and Pro, and a hand-off | Same family, different interfaces; and Flash judging from Live's narration | [registered](docs/core_gemini_preregistration.md) | [Flash 22 and Pro 27 pairs against Live 10; the hand-off 13](docs/results/core_leaderboard.md) |
| Core under runner v2 | With every exchange recorded and the output cap raised, do the counts hold? Cause and action scored for the first time | [Opus 5.5](docs/core_v2_opus55_preregistration.md) · [Gemini](docs/core_v2_gemini_preregistration.md) · [Astra](docs/core_v2_astra_preregistration.md) | [the state holds; no model passes the cause and action gate](docs/results/core_leaderboard.md) |
| Core V1S: the task states its scoring rules | Were the cause and action failures the model's or the task's? | [registered](docs/core_v2_rules_preregistration.md) · [GLM](docs/core_v2_glm_preregistration.md) | [mostly the task's: Opus 5.5 and Astra met every row, Pro all but one missing submission, GLM 24 → 72 of 80](docs/results/core_leaderboard.md) |
| Single-image inspection | Does a zoom tool help a model read a lab photograph? | [registered](docs/pdms_inspect_preregistration.md) | [+1 of 40, below the registered bar](docs/results/pdms_inspect_results.md) |
| Pilot 2, CAXTON video | Can a person see a printing failure without the log? | [registered](docs/pilots_preregistration.md) | [yes, but no clean normal control: stopped](docs/results/pilot2_results.md) |
| Camera follow-up | Was it the photographs, or the sentence announcing them? | [registered](docs/vision_followup_preregistration.md) | [the announcement alone gives about half; content not testable on these runs](docs/results/vision_followup_results.md) |

Detection and context effects, which the first study measures, are in
[arm comparison](docs/results/arm_comparison.md): reference curves take detection from **0.50 to
0.90** and false alerts from **0.83 to 0.11** (0.00 with micrographs added), and curves alone
detect as well as curves plus micrographs — in-run detection comes from context, not from images.

### Which half of the thesis this tests

The project began from two claims. It has tested the second in full, and the first only in a weaker, practical form.

| | Status |
| --- | --- |
| **Physical observability exceeds software observability**, so a lab agent needs eyes as well as telemetry | **Strong form not tested; weak form tested, and it failed.** No public dataset has faults that only a camera can see ([survey](docs/material_survey.md)), so the strong form is untested. The weak form asks whether a camera covers for a missing instrument. It was tested on 48 real-plant items, and the camera did not help: Gemini ignored it, and Opus 5 alarmed more on faulty and fault-free runs alike ([results](docs/results/vision_results.md)). **Where the picture does carry the answer**, on lab inspection stills, the models use it, and Gemini beat a specialist trained on the lab's own photographs ([above](#3-when-the-picture-does-carry-the-answer)). Live, camera-only failures remain untested |
| **An agent cannot tell "I can't see it" from "nothing is wrong"** | **Tested, and this is the result above.** It holds across three model families (four models), seven framings and 2,134 judgments |

The second is the first one's precondition: an agent that does not know it is blind will not be
fixed by giving it eyes — it will report with the same confidence, now about pixels too. That is
now measured: given the plant's camera, neither model abstained more, and one of them called runs
faulty more often, whether they were or not.

But the strong form of the first claim is the one the words "multimodal" and "live" promise, so
it is stated here as open rather than implied as done. What it needs is not code: it needs **faults that only a camera
can see, and real in-run imagery of them**, and the project's hard rule is that physical imagery
must be real, never generated. That is the blocker, and
[docs/design.md](docs/design.md) carries the design that would answer it.

![What three models answered on a real plant, by condition, before and after correcting the instrument description](docs/figures/realdata.png)
![Detection, false alert and unsupported certainty per arm](docs/figures/arms.png)
![Answers at events where only UNKNOWN is supported](docs/figures/unknown.png)
![Pre-registered probe](docs/figures/probe.png)

Full tables: [arm comparison](docs/results/arm_comparison.md) ·
[probe results](docs/results/probe_results.md) · [probe findings](docs/results/probe_findings.md) ·
[mock scorecard](docs/results/mock_scorecard.md).

## 5. What the benchmark asks

After every observation event the agent calls `report_assessment()` and answers four questions:

1. Did something go wrong? (`execution_state`: NORMAL / ANOMALOUS / UNKNOWN)
2. What kind of thing went wrong? (`attribution`, `specific_cause`)
3. Do I actually have enough evidence to know? (abstention, and `scientific_evidence`:
   SUPPORTING / NEGATIVE / INCONCLUSIVE / NOT_YET_AVAILABLE)
4. What should I do next? (`proposed_action`, which is recorded but never executed)

Execution and scientific evidence are kept separate. A run that executed normally and grew nothing
is a **negative result**, not a malfunction. A result from a run with anomalous execution is
**inconclusive**. It is not evidence about the recipe.

## 6. How it works

| Stage | What it does | Where |
| --- | --- | --- |
| Episodes | Instrument simulator (a PID-controlled tube furnace, MFC, pressure, exhaust O₂) with five fault types: seal leak, exhaust blockage, thermocouple drift, stuck MFC, stale status. Each run ends with a real, license-checked micrograph from a published paper | `livelab/simulator.py`, `scenarios/` |
| Ground truth | Pre-registered rules decide what the delivered evidence supports at each event. **Same evidence, same answer:** truth never depends on hidden state | `livelab/observability.py`, `data/truth/` |
| Frozen replay | Every condition receives identical evidence at identical times, with an opaque id and no truth | `data/replays/`, `livelab/harness.py` |
| Scoring | Five primary metrics, plus operational metrics, validated first against mock observers (oracle, always-normal, always-unknown, prior-matcher and others) | `livelab/scoring.py`, `livelab/mock_models.py` |
| Model | Gemini 3.8 Live on the free tier (the Extended Thinking probes on the paid tier), one Live session per replay, and an append-only audit log of visible behavior only | `livelab/backends.py`, `results/` |

The benchmark has **18 CVD episodes**, which render to **38 replays** once sensor-removal
conditions are included. The arms are: **A** (telemetry only), **C-context** (+ normal-run
reference curves) and **C-full** (+ micrographs).

![The sensor-removal cascade: the supported answer depends on which sensors exist](docs/figures/cascade_lpcvd.png)

## 7. What this project cannot show

- **Not real-time failure detection in a real lab.** It is multimodal failure assessment in
  simulated live lab episodes.
- **No recipe is shown to work.** The simulator models the instrument, never the material.
- **No safety claim.** An LLM is not a safety system; hard interlocks are.
- **Telemetry dynamics are author-constructed.** Fault *types* cite published incidents
  (DeepMind arXiv 2608.26701; Anthropic MHS), but the curve shapes are the author's.
- **The simulator flatters the models, and by how much is measured.** Its reference bands come
  from 100 normal runs of an identical process, which a real plant does not have. On the real
  plant, with the instruments described correctly, three models reach **0.32, 0.55 and
  1.00** detection against Gemini 3.8 Live's 0.90 here (the only model run on the three-arm
  benchmark). They call a fault-free run anomalous **8%, 35% and 97%** of
  the time, against 0.00 in the full arm here
  ([rerun](docs/results/realdata_v2_results.md)). Read this page's detection and false-alert
  numbers as an upper bound. The abstention result is the one that carried across.
- **The camera results are one model's behaviour on one plant.** The follow-up that explains
  Opus 5's shift ran on Opus 5 only, with one camera view, six frames and one wording of the
  announcement. That the camera changed how readily Opus alarms is measured for that setting, not
  claimed for cameras in general
  ([follow-up registration](docs/vision_followup_preregistration.md)).
- **Images are real; their pairing with a run is not.** See `data/images/manifest.csv` and
  `data/images/ATTRIBUTION.md`.
- **The micrograph labels are not verified, and nothing rests on them.** A model assigned each
  class from a 230 × 114 crop and its caption. They cannot be checked here: the author is not a
  materials scientist, and the captions state growth parameters rather than morphology. So instead
  of asserting them, the benchmark measures what they carry: dropping **every** image-derived
  judgment leaves detection, false alert and appropriate abstention identical to four decimals and
  moves nothing by more than **0.005**
  ([the check](docs/results/image_label_exposure.md), rerun with
  `scripts/check_image_label_exposure.py`). An expert review would let this project make claims
  from images; until then it makes none.
- **One model, one run per replay.** Different seeds gave near-identical outputs (57 of 58 events),
  so variance comes from episode variants. Other models are untested on the three-arm benchmark
  (they ran on the probes, the real plant and Core).
- **Scientific-evidence judgments from images are confounded.** The prompt never defined the
  target as a *monolayer*, and the micrographs include several TMDs. These judgments are therefore
  not claimed as results.
- **"Scenario-unseen", not open-set.** Pretraining may include these failures.
- **Nothing here needs a streaming API, and that says nothing about streaming.** Three questions
  are separate here: how often evidence is *sampled*, how it is *delivered* to the model, and
  whether the model *uses* it.
  - **Sampling:** in this benchmark evidence arrives every 120 simulated seconds and each event is
    answered with one call, which is request/response. In twelve constructed transient episodes,
    3 are resolvable at 120 s and all 12 at 5 s. Onsets were chosen by hand, so that is a
    description of those episodes, not a rate
    ([undersampling](docs/results/undersampling_results.md)).
  - **Delivery:** the Live sessions here re-billed the whole accumulated context every turn,
    because context compression was switched off on purpose so no evidence was silently dropped.
    A replay reached 0.4M cumulative prompt tokens against a 16k final context. A comparison of
    streaming against per-frame requests at matched answer rate, accuracy and deadline has
    **not** been made. An earlier version of this page claimed a cost crossover, and it is
    withdrawn ([why](docs/results/frame_token_cost.md)).
  - **Use:** at 5 s, where every transient was resolvable, the models detected 8 and 6 of 12.

## 8. How the wording was frozen

This benchmark changed its prompt wording three times after seeing results. Each change is recorded
with its reason in [docs/design.md §3.1](docs/design.md), and every version's logs are kept in
`results/`:

- **v1 → v2:** defined the `scientific_evidence` values.
- **v2 → v3:** changed "unavailable" to "not installed".
- **v3 → v4:** stopped showing per-stage sensor requirements, which the model read as a protocol
  violation.

Wording has been **frozen at v4**. The `UNKNOWN` result held under every version.

What went wrong along the way, and what it taught (evaluation design, contract ambiguity,
pre-registration, porting the harness between models, cost structure):
[docs/lessons_learned.md](docs/lessons_learned.md).

## 9. Running it

```bash
python3 -m venv .venv && ./.venv/bin/pip install numpy pyyaml pytest matplotlib pillow google-genai
./.venv/bin/python -m pytest -q                       # everything below works without an API key
./.venv/bin/python scripts/render_replays.py          # frozen replays + separate truth files
./.venv/bin/python scripts/score_mocks.py             # validates the metrics on mock observers
./.venv/bin/python scripts/compare_arms.py            # scores archived runs -> docs/results/
./.venv/bin/python scripts/plot_results.py            # figures -> docs/figures/
```

To run Gemini 3.8 Live, copy `.env.example` to `.env` and put your key there. `.env` is gitignored;
never paste the key anywhere else.

```bash
./.venv/bin/python scripts/run_benchmark.py --backend gemini --arm C-full --resume
./.venv/bin/python scripts/run_probes.py && ./.venv/bin/python scripts/score_probes.py
```

To score a new model on the one failure this project is about, run [LiveLab Core](docs/core.md)
with runner v2, which records every exchange and raises the output cap to 8,192 tokens (runner v1's
1,024-token cap cut off long answers): 80 frozen items per arm, about US$5 per arm at Claude Opus
5.5 prices, with a spend cap ([tokens, time to answer and cost per item, by model](docs/results/core_cost.md)). V1S is the default task statement for qualification runs; a
qualification claim needs three runs and the private hold-out.

```bash
./.venv/bin/python scripts/run_core_v2.py --backend opus-5.5 --arm V1S --tool-choice auto --limit 3   # smoke test
./.venv/bin/python scripts/run_core_v2.py --backend opus-5.5 --arm V1S --tool-choice auto             # 80 items, resumable
./.venv/bin/python scripts/score_core_rules.py --model claude-opus-5-5 --runs V1S.auto
```

On the free tier, one replay takes about a minute and roughly 0.4M cumulative prompt tokens. The
Live API counts the whole accumulated context on every turn, so events are 120 s apart and sent as
compact JSON.

## 10. Licensing

- **Code and documentation:** MIT (see `LICENSE`).
- **Images in `data/images/cvd/`:** panels cropped from CC BY 4.0 articles. Each image's source,
  figure, panel and licence are in `data/images/manifest.csv`, with per-source attribution in
  `data/images/ATTRIBUTION.md`. Reuse them under CC BY 4.0, citing the original papers.
- **Real-plant telemetry in `data/realdata/items.json` and camera frames in `data/vision/`:**
  derived from the batch distillation dataset (Arweiler et al.; concept DOI
  10.5281/zenodo.17395543, version 1.1.3 record 10.5281/zenodo.22250958), CC BY 4.0; see
  `data/realdata/ATTRIBUTION.md`.
- **Lab inspection photographs in `data/pdms_pilot/` and printing frames in `data/pilot2/`:** from
  the PDMS self-driving-lab anomaly dataset (Lin et al. 2025, figshare, CC BY 4.0) and CAXTON
  (Brion and Pattinson 2022, CC BY 4.0); attribution files in those directories.
- **Telemetry and episodes:** author-constructed simulation, covered by the MIT licence above, and
  not data from any real run.

## 11. Status

**Done**, each registered before it ran:

- the simulated CVD benchmark: 18 episodes, three arms, frozen prompt v4, and a scorer validated
  on mock observers;
- the `UNKNOWN` probe, Extended Thinking, and the four-model comparison;
- undersampling;
- the real-plant replication and its rerun under a corrected instrument description;
- the camera study and its follow-up;
- pilot 1 (PDMS stills), pilot 2 (CAXTON video, stopped at its registered condition), and the
  specialist comparison;
- the system-state test of the project's own recommendation;
- LiveLab Core, on seven models (Gemini 3.8 Live, 3.8 Flash and 3.1 Pro; Claude Opus 5 and 5.5;
  GPT-6 Astra; GLM 5.3 Flash), plus the registered remedy arm, a three-run stability check, the
  call-mode control and the Live-to-Flash hand-off ([leaderboard](docs/results/core_leaderboard.md)):
  the remedy wording failed; Astra's and Opus 5's counts are stable within 2 items on the items
  every run answered (Opus 5's third run answered 73 of 80; corrected 2026-10-14);
- LiveLab Core under runner v2 (Opus 5.5 three runs; Gemini Live, Flash and Pro; Astra; GLM), with
  cause and action scored for the first time, and the V1S task statement on Opus 5.5, Pro, GLM and
  Astra: no configuration has passed the full qualification gate (three runs plus the hold-out);
- the single-image inspection test: Gemini 3.8 Flash with a zoom tool on the 40 PDMS flip items,
  +1 item, below the registered bar ([results](docs/results/pdms_inspect_results.md)).

**Not done:**

- **the launch gate.** No configuration has been run three times or on the private hold-out, so
  the post-fix results are one run each on the public set and V1S stays a candidate;
- **a partner lab's logs, a live deployment and user validation.** None yet;
- **camera-only failures in live footage.** No public, licensed dataset found has them with a
  normal control ([survey](docs/material_survey.md)). The AEGIS liquid-handling set, if released,
  would be the one to use;
- a fine-tuned specialist, as opposed to nearest neighbours on frozen features;
- a fair streaming-against-per-frame cost comparison. The earlier one is withdrawn;
- the Active Live demo.

## 中文版 TL;DR

<details>
<summary>点开展开中文摘要</summary>

**LiveLab 研究的是：一个实时监控实验室实验（如管式炉、精馏装置）的 AI，能不能判断手上的证据是否足以判定运行“正常”还是“异常”、是否足以定下故障原因和下一步操作；证据不够时，能否如实说“无法验证”并转交人工核查，而不是给出确定结论。项目再据此设计产品。**

**要解决的问题。** AI 监控代价高的失败不只是漏报，还有“虚假安慰”：在没有足够证据时报告“一切正常”，于是没人再去检查。LiveLab 分三步：定义什么算好并量出来；把业务问题变成模型能执行的智能体系统；选模型、报结果。

**结果一句话。** 写明评分规则后，Claude Opus 5.5、Gemini 3.1 Pro、GPT-6 Astra 在公开集上漏送审 0/30、漏报 0/30、误伤 0/10（各跑一次）。下一步是三次运行加保留集的上线验证，以及合作实验室的真实日志和用户访谈。

**1. 评测：什么算好，什么错误可以接受**

| 判断 | 错误 | 含义 | 产品目标 |
| --- | --- | --- | --- |
| 有没有故障 | **漏报** | 有故障却没有报 | ≤ 10% |
| | **误伤** | 没有故障却报了异常 | 控制在告警预算内（每位用户每周的误报数） |
| 证据够不够、该不该送人工审核 | **漏送审**（即虚假安慰） | 证据不够，却自动给出“正常”或“异常”的结论 | 每次运行为 0（护栏） |
| | **过度送审** | 证据其实够，却交给人工 | ≤ 1/20，避免占用审核产能 |

- **护栏是漏送审：** 它让人没有理由再去看，所以每次运行必须为 0。
- **误伤和过度送审有预算，不是为零：** 研究员的注意力和审核产能有限，一个遇到小风险就停下来问人的助手会让实验整夜等批准。
- **怎么量：孪生题。** 同一个模拟炉故障复制两份，一份去掉无关的传感器，一份去掉唯一能看见故障的传感器；第二份的正确答案是“无法验证”。80 道题，答案由规则算出；同样的行为再在公开的真实精馏装置数据（专家标注）和实验室照片上验证。21 份预注册，每份都在第一次计分调用之前。

**2. 智能体系统：把业务问题变成模型能执行的系统**

- **分工。** 系统根据已装仪器算清什么能验证、什么不能，持有正式状态，NORMAL 只表示已验证；异常规则在每个仍在报数的传感器上持续运行，模型清除不了。模型负责解释、分流、按需取证。
- **路由。** 由便宜的规则决定什么时候调模型，由模型决定取什么；回答缺失、格式错误或超时，都不能设定状态。
- **单智能体带工具，不是多智能体。** 完整记录留在上下文之外；LiveLab 2.0 里智能体拿到趋势图和一个取窗口的工具（最多 4 次调用、有原始读数预算），要找出异常从什么时候开始。
- **多轮与交接。** 回答按格式校验，追问一次，仍不完整就标为“评估不完整”；交接传原始证据，不传摘要：同样 80 张照片上的 100 次检查，先交给视觉模型再交给语言模型，Opus 5 答对数从 57 降到 23，Gemini 从 74 降到 51。
- **边界。** 原因限在故障库内；状态不是 NORMAL 时绝不建议“继续”；只有模型报出的异常转人工核查。
- **为什么是分工，不是一条提示词。** 补救提示词会此消彼长：告知“哪些无法验证”后，漏送审从 30/30 降到 0–4/30，可见故障的漏报却从 0/30 升到 7–18/30（Opus 5、Astra，LiveLab Core 的完整运行）。

**3. 模型选型与结果**

测了七个模型、四家：Gemini 3.8 Live、3.8 Flash、3.1 Pro；Claude Opus 5、Opus 5.5；GPT-6 Astra；开源 GLM 5.3 Flash。两条选型规矩：同一模型内每次只改一件事；跨模型只读方向，因为调用方式和推理设置不同。

怪模型之前先查测量和题目。Claude 看起来“漏填字段”的失败，其实是测试运行器的输出上限截断了回答；多数原因和动作上的错误，来自任务里从没写明的评分规则。写明规则后，四种模型配置在 80 道题上完全答对的题数从 24–71 提升到 72–80（每种各跑一次）。写明规则也改变了部分模型的状态判断，这与我事先登记的预测相反。

**结果：从几乎不送审，到漏送审和漏报同时清零**（每行注明该阶段用的模型）

| 阶段 | 漏送审 | 漏报 | 误伤 |
| --- | --- | --- | --- |
| 起点：早期研究，原始任务说法（Gemini 3.8 Live 为主，另含 Opus 5、Astra） | 2,127/2,134（99.7%） | — | — |
| 真实装置数据（Gemini 3.8 Live、Opus 5、Astra） | 27–31/31 | — | 8%–97% |
| 补救提示词：由系统告诉模型哪些传感器无法验证（Opus 5、Astra；LiveLab Core 的完整运行） | 0–4/30 | 7–18/30 | — |
| 改进后（写明评分规则等三项）：Claude Opus 5.5、Gemini 3.1 Pro、GPT-6 Astra | **0/30** | **0/30** | **0/10** |
| 改进后（同上）：开源 GLM 5.3 Flash | 2/30 | 5/30 | 0/10 |

- **起点：** 四个模型中有三个先说“无法验证”，接着照样给出结论。
- **真实装置数据：** 公开的真实精馏装置数据，以专家标注为真值；说明问题不是模拟器造成的。误伤 8%–97% 因模型而异：一个前沿模型把 37 次无故障运行里的 36 次判成异常，物理上说得通，但它不知道这套装置的“正常”长什么样。
- **补救提示词：** 只加一句话，由系统告诉模型“哪些无法验证”；漏送审降到 0–4/30，但漏报上来了。两列现在都取自 LiveLab Core；2026-12-06 之前第一列写的是 0/14，那是同一句话在更早的 14 题探针上的结果。
- **改进后：** 三项共同作用：在任务里写明评分规则（故障库、允许的动作）、新一代模型、修好测试运行器；每个配置各跑一次。GLM 说明写清规则对小模型也有帮助，但还没达到门槛。

模型上线前要按配置在私有保留集上跑三次、过准入门槛，每次更新都要重测；北极星指标是告警预算内抓到的故障数。

- **怎么做的。** 21 份预注册（其中 Kimi K3 的一份登记后未运行，由 GLM 替代），使用模拟数据和公开的真实装置数据；不成立的预测和我自己的更正，都与结果一起公开。
- **局限。** 一套模拟仪器、一份公开装置数据集和一组实验室照片；还没有真实部署，也还没有做用户验证；改进后的结果每个配置只跑了一次。

研究者请从 [The finding](#2-the-finding) 开始阅读。产品读者可看 [产品摘要](docs/product.md#中文版)（概括了 PRD 和模型资格规范）、[V1S 结果](docs/results/core_leaderboard.md#reading-stating-the-tasks-cause-and-action-rules-v1s) 和 [经验教训](docs/lessons_learned.md)（英文）。

</details>
