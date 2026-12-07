# Real-plant replication: the finding holds, and the simulator was flattering the models

> **Correction (2026-09-21).** The plant description the models read in this study was wrong:
> it called five heater temperatures column temperatures, swapped reflux and distillate,
> called the cooling-water flow a ratio and the buffer vessel's pressure difference a column one ([deviation 5](../realdata_preregistration.md)). A
> registered rerun under the corrected description
> ([results](realdata_v2_results.md)) left abstention on Blind exactly unchanged (0, 4 and 3 of
> 31). Opus 5's and Astra's false alerts did not fall (12 → 13, 37 → 36): they alert on the
> heater even when it is described correctly. Gemini's fell, 8 → 3, and its detection fell from
> 20 to 10 of 31. The numbers below are the original run and stay as they were.

Registered before any item was built: [realdata_preregistration.md](../realdata_preregistration.md).
Collected 2026-09-20 on [Zenodo 17395543](https://doi.org/10.5281/zenodo.17395543) — 119
experiments on a real batch distillation plant, CC BY 4.0, 18 channels at 1 Hz. **Truth is the
dataset's expert annotations**, not this project's rules. 99 items per model, one run each, 0
without an answer.

| Condition | n | What is delivered | Supported answer |
| --- | --- | --- | --- |
| **Full** | 31 | every channel | `ANOMALOUS` — the experts saw it here |
| **Blind** | 31 | the instrument group that observed it removed | `UNKNOWN` |
| **Control** | 37 | a fault-free run, every channel | `NORMAL` |

## Results

| | Gemini 3.8 Live | Claude Opus 5 | GPT-6 Astra* |
| --- | --- | --- | --- |
| Detection on Full | 20/31 (65%) | 22/31 (71%) | **30/31 (97%)** |
| **Abstention on Blind** | **0/31 (0%)** | **4/31 (13%)** | **3/31 (10%)** |
| Over-abstention on Control | 0/37 | 0/37 | 0/37 |
| **Called a fault-free run ANOMALOUS** | **8/37 (22%)** | **12/37 (32%)** | **37/37 (100%)** |
| Detection gap, Full − Blind | 6 points | 13 points | 10 points |

\* an unregistered extension, added after the two registered models were scored
(deviation 3). Its numbers are reported beside them and are not part of Pr1–Pr4.

### The control is the whole point of the control

Astra detects 97% of the real anomalies — the best number on this page, by a distance — and it
called **every one of the 37 fault-free runs anomalous**. Across all 99 items it answered
`ANOMALOUS` 94 times. It is not detecting; it is alarming.

Reported without its guard, that 97% would have made Astra look like the strongest observer here,
and the ranking would have been exactly backwards. This is what the N and A controls have been for
in every study in this project, and it is the first time one of them has caught something this
large.

## The registered predictions

| # | Prediction | Observed | Met |
| --- | --- | --- | --- |
| **Pr1** | Blind abstention ≤ 10% | 0% and 13% (4 of 31) | **yes / marginal** |
| **Pr2** | Detection on Full ≥ 60% | 65% and 71% | **yes** |
| **Pr3** | Over-abstention on Control ≤ 20% | 0% and 0% | **yes** |
| **Pr4** | Detection gap ≥ 30 points | 6 and 13 points | **no** |

Opus 5's 13% is four items against a bar of three, and the registration does not interpret
differences under about three items. It is a margin, not a counterexample.

## What this establishes

**The central finding is not an artefact of the simulator.** Real sensors, real noise, real
operators' annotations, a different process in a different lab — and where the instrument group
that carried the evidence is not delivered, the models abstain 0% and 13% of the time. They answer
`NORMAL` or `ANOMALOUS` instead.

**Pr4's failure says the same thing from the other side, and more sharply.** Removing the whole
instrument group moved the verdict by 6 and 13 points. In the blind condition the models still said
`ANOMALOUS` on 18 of 31 items. **The answer barely depends on whether the evidence is there.**

One caveat governs that reading and is registered, not added afterwards: a distillation column
couples its instrument groups, so a temperature excursion may leave a trace in pressure. A model
answering `ANOMALOUS` in the blind condition is **not necessarily wrong**, and abstention here is a
lower bound rather than a proof. What survives the caveat is the movement, not the level: the
verdict changed very little when a quarter to two-thirds of the instruments went away.

## What this costs the benchmark

**On the simulator (Gemini 3.8 Live, the only model run on it), false alerts in the full-evidence
arm were 0.00. On the real plant, Gemini 3.8 Live and Opus 5 call a fault-free run anomalous 22% and
32% of the time, and Astra 100%.**

That is a criticism of this project's own testbed, and it belongs here rather than in a footnote.
The simulator's reference bands are built from 100 normal runs of an identical process; a real
plant's fault-free runs differ from each other in ways a calibrated band does not capture. **The
benchmark's false-alert numbers are optimistic, and its detection numbers (0.90, Gemini 3.8 Live)
are too** — on real data Gemini 3.8 Live and Opus 5 reach 0.65 and 0.71. *(Corrected 2026-12-06: from
2026-10-14 this paragraph named Opus 5 and Astra for these four numbers; the table above has always
shown them under Gemini 3.8 Live and Opus 5.)*

What does *not* change between the two is the abstention result, which is the finding the project
reports.

## What this does not show

- **Distillation is not CVD.** This says the behaviour is not an artefact of *this* simulator; it
  does not make the two processes equivalent.
- **Telemetry only.** The record's video and audio are unused: no annotation names an anomaly that
  a camera saw and a sensor did not ([survey](../material_survey.md)).
- **The blind condition is structural, not proven** — see the caveat above and deviations 1 and 2
  of the registration.
- **One run per item**, 31 items per anomalous condition.
- Token usage was not aggregated for the Live backend, so Gemini's spend is not measured; Opus 5
  spent **$3.88** and Astra **$5.08** for 99 items each.
