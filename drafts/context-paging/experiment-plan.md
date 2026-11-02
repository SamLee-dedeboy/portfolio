# Decision-model context paging for tool-using agents: status and resume plan

Status: parked 2026-11-02 after a two-day pilot. Harness, data, and results live in
`~/Documents/projects/context_paging` on Sam's laptop (a local git repository with
no commits and no remote as of parking; see section 8). Written 2026-11-02.

## 0. The claim we set out to test

When a tool-using agent's context fills up, something has to decide which earlier
tool results to shrink to a one-line placeholder (evict) and which archived results
to bring back (recall). The hypothesis was that a cheap typed decision model
(TypeSafe's Jev) can make both decisions about as well as a small LLM and close to
an oracle with hindsight, at a fraction of the cost, and that an agent paged this
way keeps its task success under a fixed context budget while spending less.

The study was pre-registered in two stages. Stage 0 labels recorded unpaged runs
with what the agent later used, and scores each decision-maker offline against
those labels. Stage 1 runs the agent online under a capped budget with each
controller and compares task success and cost. A gate between the stages had four
rules; Stage 1 was to proceed only if all four held.

## 1. What exists

- A harness (`src/cpage`, about 3,100 lines, 23 tests) that owns the agent's
  message array, so a controller can rewrite it between steps. Conditions: full
  context, oldest-first masking, TokenPilot's recent-turn rule, flagship
  compaction, agent-managed paging with archive and recall tools, Jev, a small-LLM
  judge running the identical cascade, and oracles that read the labels.
  Cache-aware dollar accounting, hidden-thinking accounting, calibrated token
  estimates, a step-drop floor, and append-only recall are all in place.
- Two benchmarks wired up: SWE-bench Verified (Docker, x86 images under emulation)
  and BrowseComp-Plus (local bm25s retrieval over the official 100k-document
  corpus, official query and grader templates, Claude as grader). Fixed splits of
  100 tasks each, 30 dev and 70 test. Test splits were never run.
- Three label sources: lexical reuse, a step-by-step flagship judge with a
  stub-visibility rule, and counterfactual replay. Merge, agreement, and gold
  routines. Two label definitions (all later uses; terminal uses excluded).
- Flagship-written rubrics for Jev: generic, SWE-bench, BrowseComp-Plus.
- Runs: full-context dev split on both Claude models (opus and sonnet), the
  32k-budget dev conditions on opus (five controllers) and sonnet (two), Stage 0
  reports, a Stage 1 pilot table, a repeatability check.
- Documents in the project folder: the protocol with amendments A1 to A7, a
  verified literature review, a findings log P1 to P19, a verification log, and
  `reports/finding1_stage0.md`, copied next to this file as `finding1-stage0.md`
  with its two figures.
- Spend to parking: about $263 on the main models, controllers, judge, and
  counterfactual labels, plus graders and rubric writing.

## 2. What we found

### 2.1 Eviction can be decided cheaply (Stage 0, the positive result)

On BrowseComp-Plus dev, with terminal uses excluded, Jev archived with precision
0.88 and recall 0.98 at a 32k budget on opus runs, and 0.86 / 1.00 on sonnet runs.
The small-LLM judge was within a few points at 5 to 30 times the cost. The oracle
that reads the labels reached precision 0.93 at the same budget, so most of Jev's
shortfall against the gate's 0.90 threshold is structural (forced cuts). Oldest-first
masking had recall 0.3 to 0.6. Jev's decisions flipped on 1.7% of repeated calls.
Full detail with figures is in `finding1-stage0.md`.

### 2.2 Predictive recall does not work in single-question episodes

Recall-at-need at the 0.5 threshold was 0.00 to 0.06 for every controller,
including the small LLM. Lowering the threshold buys each true recall with several
false ones. Two caps: the lexical candidate filter admits only about half to two
thirds of the items later needed, and among admitted candidates the scores do not
separate needed from unneeded. Re-tested after adding the agent's last tool calls
and previews of the latest results to the decision state: unchanged. The user's
message (the task) was in the state from the start; in these episodes the user
speaks once, so there is no later user turn to condition on. The multi-turn case
was never tested; that is the gap Sam wants closed.

Recommended redesign, untested: eviction stays automatic; recall becomes reactive
(an explicit recall tool, plus intercepting any tool call that would re-fetch an
archived item and serving it from the store). Note the agent-managed condition,
which also made the agent do its own eviction, scored worst on opus (24/30), so the
redesign must be tested, not assumed.

### 2.3 Online pilot at 32k (one seed, dev split, n=30)

Opus: FULL 28, STUB-OLD 27, DM 26 (an identical rerun gave 28), LLM 27, AGENT-PAGE
24, COMPACT 26 (pessimistic; a summary-accumulation bug was fixed after the run).
No condition was cheaper than FULL in cache-aware dollars. Two identical DM runs
differed by 2 questions and 1.7x in cost. Sonnet: FULL 28, STUB-OLD 25, DM 24, with
re-fetch and re-evict loops hitting the 50-step cap on four questions.

### 2.4 Where the pressure actually is

Full-context episodes are short in the median and very long in the tail.

| model | median peak context | p90 | max | episodes above 64k | full-context failures |
|---|---|---|---|---|---|
| opus | 21k | 113k | 219k | 5 of 30 | 2, both in the tail |
| sonnet | 35k | 213k | 420k | 11 of 30 | 2, both in the tail |

A 32k budget applied paging to a split where most episodes never needed it. On the
tail questions, no paging condition beat full context in one seed (opus full 4/5 vs
paging 3 to 4; sonnet full 9/11 vs paging 7 to 8), and the same question swings from
5 to 40 steps across conditions, so single-seed tail differences are noise.

### 2.5 Things that are known constraints, not findings

Editing the middle of the context invalidates the prompt cache from the edit
point, and cache writes cost about 25x cache reads, so an edit pays for itself only
after roughly 35 further steps at these sizes. This is documented practitioner
knowledge (keep the prefix stable, append only). We report cache-aware dollars as a
convention. Hidden thinking blocks on these models cannot be disabled and are
billed on every later call (about 1.5k tokens per step), which forced the step-drop
floor.

### 2.6 SWE-bench Verified produced no pressure

Opus resolved 26/29 dev instances in a median of 4 steps with a median peak context
of 3.5k tokens; a 32k budget never triggers. Kept as the no-pressure observation.
Extending it needs about 29 GB of old Docker images pruned (the Docker VM is capped
at 64 GB); the pilot did not delete them.

## 3. Decision taken on 2026-11-02

Write the Stage 0 findings up as a workshop paper, after strengthening the evidence
along three axes Sam asked for: more agent-model families, more decision-model
families, and a second benchmark that is multi-turn. The online Stage 1 comparison
stays a one-seed pilot in the paper. Not a main-venue paper as framed: the
full-context agent answers 28/30 with no budget, so a 32k budget is not binding and
the treatment can only win on cost, where cache writes beat it; and the recall
result is negative in one setting.

Parked because the strengthened design costs $1.2k to $3k in API spend and three to
four days of harness work, better covered by company funds once Sam starts a
full-time applied-scientist position.

## 4. The strengthened design

### 4.1 Full design, about $2,700 to $3,000

- Agent families (5): Claude opus and sonnet (dev done), one OpenAI model, one
  Gemini model, one open-weight model (e.g. Qwen) through a hosted endpoint.
- Decision-model families: Jev; small-LLM judges from three families (small
  Claude, small OpenAI, small Gemini or open-weight) running the identical cascade
  and rubric; a trained classifier fit on our labels with cross-validation; oracle
  and heuristics as bounds.
- Benchmarks (2): BrowseComp-Plus and τ²-bench, one domain, with a simulated user
  and deterministic grading. 100 episodes per benchmark per agent, 30 dev / 70 test.
- Labels per cell: flagship judge, a second judge from a different family (so
  Claude never grades only itself), 300 counterfactual pairs.

Per agent-by-benchmark cell, roughly:

| component | cost |
|---|---|
| 100 trajectories (plus user simulator on τ²-bench) | $30 to $60 |
| flagship judge labels | $45 |
| second-family judge | $35 |
| counterfactual, 300 pairs | $60 |
| Jev, 3 budgets x 2 rubrics | $8 |
| three small-LLM judges offline | $90 to $120 |
| total | about $290 |

Ten cells minus the two Claude dev sets already done.

### 4.2 Reduced design, about $1,200 to $1,500 (recommended)

Three agent families (drop Gemini and one Claude model), 150 counterfactual pairs
per cell, second judge on a 30-episode subset per cell, two small-LLM judge
families. Six cells at about $195 each. Still three agent families, three
decision-model families counting the trained classifier, two benchmarks including
multi-turn, and held-out test splits.

Per-unit costs these are built from (measured on the 30-episode BrowseComp-Plus dev
sets): trajectories $10 (opus) / $13 (sonnet); flagship judge $13 per set after the
cache-breakpoint fix; counterfactual about $0.20 per pair; Jev $2.50 / $6 per set
across 3 budgets and 2 rubrics; small-LLM judge $7 / $17 per set across 3 budgets.
Non-Anthropic prices are from memory and must be checked. Add 10% for one wasted
dev set per new provider.

### 4.3 Harness work before anything runs

- OpenAI-compatible adapter (also covers the open-weight endpoint): 1 day.
- Gemini adapter (full design only): 0.5 to 1 day.
- τ²-bench arm with simulated user and deterministic grading: 1 to 1.5 days.
  Pick the domain first; budget must be small enough to trigger, as episodes are
  shorter than BrowseComp-Plus.
- Trained classifier and cross-validation: 0.5 day.
- Reactive recall (recall tool + re-fetch interception), if the multi-turn arm
  is to test recall online as well: 0.5 day.

## 5. Pre-committed decision rules for the write-up

- Eviction claim holds if, on held-out test splits, Jev is within 5 F1 points of
  the best small-LLM judge and reaches precision >= 0.85 at recall >= 0.85
  (terminal excluded) for at least two of three agent families on both benchmarks.
- Recall claim ("not decidable one step ahead from the transcript") is stated for
  single-question episodes if recall-at-need stays below 0.5 at every threshold
  with false recalls exceeding true ones for every controller. The multi-turn arm
  decides whether a user turn lifts it: if any controller exceeds 0.5 at a
  threshold where true recalls exceed false ones, the claim is restricted to
  single-question settings and the multi-turn result is reported as the contrast.
- Label validity is reported as judge-vs-judge agreement and counterfactual
  agreement with the union labels; if counterfactual agreement is below 0.6 the
  eviction numbers are reported on gold labels only.
- Single-seed online numbers are reported as a pilot, never as a result.

## 6. Resume checklist

1. Make the project repository safe: initial commit, private remote. Keep `.env`
   (Jev key) and `data/` (de-obfuscated BrowseComp-Plus queries) ignored; never
   commit or print the queries in bulk.
2. API keys: Anthropic (have), TypeSafe Jev (have, in `.env`), OpenAI, Google,
   and a hosted open-weight provider, or one aggregator such as OpenRouter for the
   last three. Verify current prices and redo the estimate.
3. Re-prepare BrowseComp-Plus data with `scripts/prepare_browsecomp.py` if `data/`
   was cleaned (about 20 minutes, needs the Hugging Face datasets).
4. Decide the τ²-bench domain; install its simulator; add the bench module next
   to `src/cpage/bench/browsecomp.py`.
5. Build the adapters (section 4.3), run one 5-episode smoke test per provider
   before any dev set.
6. Run dev sets, Stage 0 labels and reports per cell, then test sets.
7. Regenerate `reports/finding1_stage0.md` through `scripts/report_finding1.py`
   extended over cells; write the paper from it.

## 7. Venues

Workshop-length paper, 4 to 8 pages, no humans. Candidates are the recurring
agent, memory, and efficient-inference workshops at NeurIPS, ICLR, ICML, and ACL;
check which are open at resume time rather than trusting a list written now.
The honest framing is a measurement paper: how much of an agent's context is
never used again, who can find it cheaply, and why anticipating recall fails.

## 8. Threats to validity, stated up front

- One recorded run per question; labels describe what the agent needed when it had
  everything.
- The judge and the rubric writer were the same model family; fixed in the
  strengthened design by the second-family judge.
- Counterfactual sample was 25 pairs against about 300 asked for.
- Retrieval is bm25s with word-count snippets, not the leaderboard's Pyserini
  setup; the answer grader is Claude, not Qwen3-32B. Neither affects Stage 0.
- The project repository had no commits and no remote at parking. If the laptop is
  lost, the harness is lost; step 1 of the checklist exists for this reason.
