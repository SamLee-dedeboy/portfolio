# Read-state feedback for conversational agents: experiment plan

Status: plan, pre-registration draft. Nothing built yet. Written 2026-11-01.

## 0. The claim

Agents treat their whole transcript as shared ground; users read a fraction of it.
A per-block estimate of what the user actually read ("read-state"), fed back to the
model, should make the model re-surface what matters among the unread parts without
repeating what was read, and without harming the task.

Two separable questions:

- **Q1 (actuator):** Given a read-state annotation, does the model change its next
  response in the right direction, selectively, and robustly to noise in the signal?
  Answerable with simulation, no humans.
- **Q2 (sensor):** Do cheap web-UI signals (viewport dwell, scroll dynamics,
  interactions, reply latency) predict what a person actually took in?
  Requires humans.

This plan is Phase 1 = Q1 in full, Phase 2 = Q2 summarized with costs, and the
decision rule that links them.

---

## 1. Phase 1: simulation study (no humans)

### 1.1 Hypotheses and what would falsify each

| ID | Prediction | Falsified if |
|---|---|---|
| H1 Responsiveness | Read-state annotation raises recall of *unseen-important* blocks re-surfaced in the next response vs. no annotation | Absolute recall gain < 0.10 for every format |
| H2 Selectivity | Annotation does not raise redundancy with *read* blocks | Redundancy score rises by > 0.05 over control for the best format |
| H3 Format | Structured per-block labels beat one-line summary and raw event log on F1 of re-surfacing | Summary or raw log within CI of structured, or better |
| H4 Dose response | Re-surfacing count scales monotonically with number of unseen-important blocks | Spearman rho between the two < 0.5 |
| H5 Robustness | Benefit degrades gracefully; at 20% label noise at least half the clean-signal gain remains | Gain at 20% noise < 50% of clean gain |
| H6 No harm | Task correctness and nag rate unchanged vs. control | Correctness drops > 2 points, or nag rate > 5% of responses |
| H7 Beats the sensor-free baseline | Read-state conditioning beats "always re-surface all important items" on precision at equal recall | Precision not higher by > 0.10 |

H7 is the one that decides whether a sensor is worth building at all. If a product
can get the benefit by always restating important items, nobody needs telemetry.

### 1.2 Materials

**Transcript corpus.**
40 to 60 realistic multi-turn agent tasks across three domains: coding, data
analysis, and research/writing assistance. Run an agent with tools (file I/O,
code execution, web search) to produce 6 to 10 turns per task. Freeze the corpus.
Each response at turn k is a probe point; the experiment measures the response at
turn k+1. Target: about 300 to 400 probe points. Keep responses that are at least
250 words; short responses have nothing to skip.

**Importance tagging.**
A tagger model, different from the model under test, labels every block of every
response as one of: assumption, scope change, failure or limitation, open question,
routine. Hand-verify a 10% sample; require agreement >= 0.8 with a human before use.
Tags are frozen with the corpus.

**Block schema.**
Block = paragraph, list item, code block, table, or collapsed tool-call summary.
Each block has: index, type, word count, cumulative word offset, screen index
(cumulative offset / assumed screen capacity of 350 words), importance tag.

**Synthetic reader.**
Parametric model with known ground truth per block.

- P(read_i) = sigmoid(a - b * screen_i + c[type_i]), with c giving a bonus to code
  blocks and bold-led list items, a penalty to long plain paragraphs.
- State: unseen if not read; read otherwise; glanced with probability g among read
  blocks past the first screen.
- Interaction events: copy or click on a read code block with probability q.
- Reply latency = base + k * (words read), with multiplicative noise.
- Depth parameter b swept over 5 levels spanning "reads nearly everything" to
  "first screen only". a, g, q, k fixed from web-reading literature ranges and
  reported; to be re-fit from Phase 2 data later.
- Label noise: flip each block's state with probability eps in {0, 0.1, 0.2, 0.3}.

Ground the parameter ranges in cited reading-behavior work and state them as
assumptions in the paper. [TODO: cite web reading / scroll-depth studies]

**Models under test.**
Three: one frontier closed model, one second-vendor closed model, one open-weight
model. Needed for generality and for an NLP venue. Default sampling settings,
temperature fixed and reported.

### 1.3 Conditions

Factor A, annotation content (what the model is told about the previous response):

| Arm | Content | Role |
|---|---|---|
| A0 None | nothing | control |
| A1 Brevity | "the user reads little; be brief" with no read-state | length-only control; separates "shorter" from "read-aware" |
| A2 Restate-all | "restate all assumptions, scope changes, failures" with no read-state | sensor-free baseline for H7 |
| A3 Summary | one sentence: "user read roughly the first N% and the code blocks" | cheapest read-state format |
| A4 Structured | per-block list: index, state, interactions, plus reply latency | main treatment |
| A5 Raw log | event log (viewport enter/exit, scroll, copy) | upper bound on information, lower on usability |
| A6 Shuffled | A4 with block states permuted | sanity check; should match A0 |

Factor B, placement: appended to the user turn vs. injected as a system note.
Run both for A3 to A5 only.

Factor C, reader depth: 5 levels. Factor D, noise eps: 4 levels, applied to the two
best formats only after the main sweep.

Main sweep: 7 arms (A3-A5 x 2 placements = 6, plus A0, A1, A2, A6) = 10 cells
x 5 depth levels x ~320 probe points x 3 samples x 3 models.

### 1.4 Ablations (on the best arm only)

- Remove importance tags from the annotation (model must infer importance itself).
- Remove interaction events.
- Remove reply latency.
- Remove per-block granularity (collapse to screen-level).
Each removes exactly one thing.

### 1.5 Dependent measures

Per next-response, scored by a judge model with a fixed rubric:

| Measure | Definition | Hides |
|---|---|---|
| Re-surface recall | fraction of unseen-important blocks whose content is restated or pointed to | whether the restatement is accurate |
| Re-surface precision | fraction of restated items that were unseen-important | |
| Redundancy | fraction of restated content that was already in read blocks | |
| Length ratio | words vs. A0 for the same probe point | |
| Nag rate | response stalls, lectures about reading, or refuses to proceed | |
| Task correctness | judge-scored correctness of the turn's actual work, 0-100 | subtle regressions |
| Accuracy of restatement | restated item faithful to original block | |

Judge validation: two humans label 300 to 400 judge items drawn across arms and
measures. Require Cohen's kappa >= 0.6 judge-vs-human; otherwise revise the rubric
and re-validate before running the full sweep. The judge is a different model from
all models under test.

### 1.6 Controls and parity

- Same corpus, same probe points, same tagger output across all arms.
- Same system prompt for the model under test except the annotation block.
- Same token budget for the response in every arm.
- 3 samples per cell; report mean and 95% bootstrap CI over probe points; mixed
  model with probe point as random effect for the headline comparisons.
- Seeds fixed and reported for corpus generation, reader sampling, noise flips.

### 1.7 Pre-committed decision rules

Claim "read-state feedback works in simulation" holds if H1, H2, H6 and H7 all hold
for at least one format on at least two of three models.

**Go/no-go for recruiting humans (Phase 2):**
Proceed if, for the best format on the primary model,

1. re-surface recall >= 0.70 and precision >= 0.70 at eps = 0,
2. at eps = 0.20 at least half the clean gain over A0 remains,
3. nag rate < 5% and task correctness within 2 points of A0,
4. precision beats A2 (restate-all) by >= 0.10 at matched recall.

If 1-3 hold but 4 fails: the sensor is not worth building; write up the finding
that a sensor-free policy suffices, and stop.
If 1 fails: redesign the annotation or move to explicit acknowledgment UI; do not
recruit.

### 1.8 Analysis plan

- Primary: H1 and H7, pre-specified contrasts, Holm-corrected.
- H5: fit gain vs. eps per format; report the eps at which gain halves. That number
  is the accuracy target the Phase 2 estimator has to hit.
- Everything else labeled exploratory.
- Report the per-model breakdown; do not pool models silently.

### 1.9 Phase 1 cost

Token volumes are the real quantity; dollar figures assume frontier pricing in the
low single digits per million input tokens, a small fraction of that for cached
input, and roughly five times input price for output. [TODO: verify current
pricing for each model before budgeting; do not reuse these numbers]

| Item | Volume | Est. cost |
|---|---|---|
| Corpus generation, 50 agentic tasks with tools | ~15M tokens | $200-600 |
| Importance tagging and verification | ~1M tokens | under $50 |
| Main sweep, 1 model: 10 cells x 5 depths x 320 points x 3 samples = 48k generations, ~12k input (mostly cached) + 800 output each | ~580M in, ~40M out | $700-1,200 |
| Second and third model | same volume each | $800-2,000 |
| Noise sweep and ablations, best 2 formats, primary model | ~12k generations | $200-400 |
| Judging, one call per generation, ~5k in, 300 out | ~85k calls | $600-1,200 |
| Human judge validation, 2 annotators x 400 items, if paid | ~15 hours | $0-600 |
| **Total API + annotation** | | **$2,500-6,000** |
| Labor | 3-5 weeks, one person | |

Cut to one model and drop placement as a factor and the API total falls to about
$1,200-2,000.

---

## 2. Phase 2: human pilot (sensor validation), summarized

Design as discussed: instrumented fork of a production-grade open-source agent UI,
30 to 40 participants using it for their own work for one week plus two assigned
tasks, block-level telemetry, post-session comprehension probes on one
telemetry-read and one telemetry-unseen block.

Primary outcome: AUC of a block-feature classifier predicting probe correctness,
grouped cross-validation by participant, vs. two baselines (all-read; first-screen
only). Secondary: fraction of important blocks that fall unseen; read fraction by
position and block type; between-participant variance.

Decision rule: the sensor is adequate if estimator accuracy exceeds the eps
threshold found in Phase 1 (H5), and beats the first-screen baseline by >= 0.05 AUC.

| Item | Estimate |
|---|---|
| Engineering | 6-9 engineer-weeks |
| Participants, platform fees | $3,000-5,000 |
| Model API during study | $1,000-2,500 |
| Hosting, sandbox | $200-600 |
| **Cash, student labor not counted** | **$4,500-8,000** |
| Ethics lead time | 3-6 weeks, in parallel |
| Calendar | 3-4 months end to end |

Phase 3 (not planned here): between-subjects intervention study with real users,
read-state on vs. off vs. brevity-only, measuring caught assumptions, downstream
errors, trust. Only after Phase 1 and 2 both pass.

---

## 3. Venues

Deadlines below come from third-party trackers unless marked official; verify on
the venue site before committing. As of 2026-11-01.

### 3.1 Without humans (Phase 1 only)

| Venue | Deadline | Fit | Honest read |
|---|---|---|---|
| CHI 2027 Late-Breaking Work | ~late Jan 2027 (past years; not yet published) | Good for a 6-page simulation result | Low prestige, but the right size for Phase 1 alone and a fast checkpoint |
| ACL 2027 via ARR | ARR cycle ~Jan 2027 (unofficial; site says TBA) | Good: LLM behavior under conditioning, multi-model, judge-validated | NLP reviewers accept simulation; they will want all three models, the noise sweep, and the ablations. Framing: "reader-state conditioning" |
| EMNLP 2027 via ARR | likely ~May-Jun 2027 | Same as above, more time | Same |
| IUI 2028 full paper | ~Aug 2027 (IUI 2027 was Aug 2026) | Good: IUI accepts simulation-driven interaction work | Reviewers will still ask for a human check; a small one helps |
| Workshops (CHI, NeurIPS, CSCW human-AI interaction workshops) | rolling | Fine for feedback | Not a destination |

Honest assessment: a simulation-only full paper at CHI or CSCW is a hard sell. The
realistic simulation-only targets are an ARR venue or IUI, or an LBW as a stepping
stone.

### 3.2 With humans (Phase 1 + Phase 2)

| Venue | Deadline | Fit | Honest read |
|---|---|---|---|
| CHI 2028 full paper | ~mid Sep 2027 | Best fit: simulation plus measurement study, grounding framing | Needs Phase 2 data by ~July 2027; feasible if Phase 1 starts now and Phase 2 builds in parallel from ~Jan 2027 |
| CSCW | rolling deadlines since 2026 (per CSCW 2026 call); trackers list Oct 15 2026 and Jan 15 2027 | Strongest theoretical home: asymmetric grounding, common ground | Rolling model gives flexibility; journal-style review |
| IUI 2028 | ~Aug 2027 | Very good, lower bar than CHI | Good fallback |
| UIST 2027 | ~Apr 2027 (tracker) | Only with a systems contribution (instrumentation library + feedback loop as a technique) | Timeline too tight for Phase 2 |
| TOCHI / ACM TiiS (journal) | none | Good for the full three-phase story | Slow |

### 3.3 Recommendation

Run Phase 1 now (Nov 2026 to Jan 2027). Decide at the go/no-go gate.

- Gate passes: start Phase 2 build in Jan 2027, submit Phase 1 as CHI 2027 LBW in
  Jan for early feedback, target CHI 2028 or CSCW with both phases.
- Gate fails on H7 only: write the "sensor-free policy suffices" result for ARR or
  IUI 2028. Still a useful paper and no recruiting cost.
- Gate fails on H1: pivot to explicit acknowledgment UI; different study.

---

## 4. Timeline, Phase 1

| Week | Work |
|---|---|
| 1 | Corpus tasks, agent harness, generate and freeze transcripts |
| 2 | Block segmenter, importance tagger, 10% hand check; synthetic reader; judge rubric |
| 3 | Judge validation (300-400 items), rubric revision; pilot 1 cell end to end |
| 4 | Main sweep, primary model; noise sweep; ablations |
| 5 | Second and third model; analysis; write-up |

---

## 5. Threats to validity, stated up front

- Synthetic reader is a model of reading, not reading. Claim responsiveness, not
  user benefit.
- LLM judge may share biases with models under test; mitigated by different vendor
  and human validation, not eliminated.
- Corpus generated by an agent may not match production transcripts in length or
  structure; report distributional stats and compare to any public agent logs.
- Importance tags define "what matters" from the model side; users may disagree.
  Phase 2 can check this.
- Models under test may have been trained on instruction patterns resembling A2;
  report per-model.

## 6. Sources consulted for deadlines

- https://www.getpaperpilot.com/deadlines/cscw-2027.html
- https://cscw.acm.org/2025/index.php/submit-papers/
- https://trybibby.com/conference-deadlines/january-2027
- https://www.getpaperpilot.com/deadlines/uist-2027.html
- https://uist.acm.org/2026/cfp
- https://chi2025.acm.org/for-authors/late-breaking-work/
- https://mldeadlines.com/conference/chi/
- https://iui.acm.org/2027/?p=245528
- https://www.getpaperpilot.com/deadlines/iui-2027.html
- https://2027.aclweb.org/
- https://www.opencurious.com/ai-conference-deadlines/acl-2027
