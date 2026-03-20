# Autoresearch → Ad Performance Optimization
## Full System Explanation + Adaptation Spec

---

## PART 1: HOW AUTORESEARCH WORKS (Full Explanation)

### The Core Idea

Autoresearch is a **self-running research loop** where an AI agent autonomously
conducts experiments overnight. Instead of a human researcher tweaking
hyperparameters, the agent does it continuously — modifying code, running
experiments, measuring results, keeping improvements, discarding failures, and
repeating forever until manually stopped.

The pattern is dead simple:

```
Modify → Execute → Measure → Keep or Revert → Repeat
```

### The Three-File Architecture

The system is intentionally minimal: three files with clearly separated
responsibilities.

**1. `prepare.py` — The Immutable Contract**
This file is never touched by the agent. It defines:
- The data pipeline (what data is used)
- The evaluation function (`evaluate_bpb()`) — the one true metric
- Fixed constants like `TIME_BUDGET = 300` seconds

Its immutability is the key design decision. By locking the metric and data
pipeline, every experiment is perfectly comparable. The agent cannot cheat or
drift the goalposts.

**2. `train.py` — The Agent's Playground**
The only file the agent modifies. It contains:
- Model architecture (layers, dimensions, attention heads)
- Optimizer settings (learning rates, momentum, weight decay)
- Training hyperparameters (batch size, warmup, schedule)

The agent edits this file, commits the change to git, runs it, and either
keeps the commit or reverts with `git reset --hard`.

**3. `program.md` — The Agent's Instructions**
A human-written markdown file that tells the AI agent exactly how to behave.
Not code — natural language rules. This is what makes the system work:
a behavioral contract written in plain English that the agent follows precisely.

### The Experiment Loop (Step by Step)

```
SETUP (one time):
  1. Agent reads README.md, program.md, prepare.py, train.py
  2. Creates results.tsv with headers
  3. Runs baseline (unmodified train.py) to establish starting metric

LOOP (runs forever until manually stopped):

  [IDEATION]
  - Read current best result from results.tsv
  - Propose a change (increase LR, change architecture, etc.)
  - Edit train.py with the change
  - git commit with a descriptive message

  [EXECUTION]
  - Run: uv run train.py > run.log 2>&1
  - Fixed 5-minute training budget enforced
  - Kill if exceeds 10 minutes (something is wrong)

  [MEASUREMENT]
  - grep "^val_bpb:" run.log → extract the metric
  - If not found: crash — debug if simple, skip if fundamental

  [DECISION]
  - Compare new val_bpb to current best
  - If LOWER (better): keep commit, advance branch frontier
  - If EQUAL/HIGHER:   git reset --hard, try something else
  - If CRASHED:        git reset --hard, log as crash

  [LOGGING]
  - Append row to results.tsv:
    commit_hash | val_bpb | memory_gb | status | description

  - Repeat forever. Never ask for permission.
```

### The Metric: Bits Per Byte (val_bpb)

The metric is the single source of truth. Lower is better.
It's vocabulary-size independent, so experiments with different model
configurations are directly comparable.

```
val_bpb = total_cross_entropy_in_nats / (log(2) × total_target_bytes)
```

### The Results Log: results.tsv

```
commit    val_bpb     memory_gb  status   description
a1b2c3d   0.997900    44.0       keep     baseline
b2c3d4e   0.993200    44.2       keep     increased matrix LR to 0.04
c3d4e5f   1.005000    44.0       discard  switched to GeLU activation
d4e5f6g   0.000000    0.0        crash    doubled model width (OOM)
```

Every decision is logged. Every improvement is preserved in git.
Every failure is reverted. The human reviews results the next morning.

### Why This Works

1. **Comparable experiments** — fixed time budget + fixed metric = apples-to-apples
2. **Safe iteration** — git-based keep/revert means you can't accidentally lose a good state
3. **Autonomous** — agent never asks for permission, runs while you sleep
4. **Auditable** — every decision logged with commit hash and description
5. **Minimal** — one file modified, one metric tracked, one log file

---

## PART 2: YOUR EXISTING AD SYSTEM (As I Understand It)

Before mapping the methodology, here is the system you described:

```
┌─────────────────────────────────────────────────────────────┐
│                    KPI DASHBOARD TOOL                        │
│  - Reads ad KPIs from Facebook + Instagram                   │
│  - Reads Instagram post KPIs                                 │
│  - Provides structured performance data                      │
└─────────────────────────────────────────────────────────────┘
                            ↓ feeds into
         ┌──────────────────┼──────────────────┐
         ↓                                     ↓
┌─────────────────┐                   ┌─────────────────┐
│  FACEBOOK AGENT │                   │ INSTAGRAM AGENT │
│  - Reads FB KPIs│                   │ - Reads IG KPIs │
│  - Analyzes     │                   │ - Analyzes      │
│  - Recommends   │                   │ - Recommends    │
└─────────────────┘                   └─────────────────┘
         │                                     │
         └──────────────────┬──────────────────┘
                            ↓
               ┌────────────────────────┐
               │   ORCHESTRATOR AGENT   │
               │  - Cross-platform      │
               │  - Unified insights    │
               │  - Top-level strategy  │
               └────────────────────────┘
```

This is your current system: **analysis + recommendations**.
What it does NOT yet do: **act, test, and learn autonomously**.

The autoresearch methodology adds the missing loop:
**execute the recommendation → measure the result → keep or revert → repeat**.

---

## PART 3: THE ADAPTED ARCHITECTURE

### Mapping autoresearch → Ad Optimization

| autoresearch concept | Ad Optimization equivalent |
|---|---|
| `train.py` | Ad creative config (copy, headline, CTA, audience, creative) |
| `prepare.py` | KPI dashboard tool (immutable data source + metric definitions) |
| `program.md` | Agent behavioral instructions (how to generate variations, what to test) |
| `val_bpb` | Primary KPI (e.g. ROAS, or a composite score) |
| Training run (5 min) | Evaluation window (e.g. 6-24 hours of spend) |
| `git reset --hard` | Pause/archive the underperforming variant |
| `results.tsv` | Experiment log (variant_id, KPIs, status, description) |
| Git commit | Ad variant record (what changed, when, result) |
| TIME_BUDGET | Minimum spend threshold before evaluation |

---

### The New Three-File Architecture

**1. `kpi_reader.py` — The Immutable Contract (replaces `prepare.py`)**

```python
# NEVER MODIFIED BY THE AGENT
# This is the source of truth for all metrics

def get_ad_kpis(variant_id: str, platform: str, window_hours: int) -> dict:
    """
    Reads KPIs from your dashboard tool API.
    Returns standardized dict regardless of platform.

    Returns:
        {
            "impressions": int,
            "clicks": int,
            "spend": float,
            "conversions": int,
            "revenue": float,
            "ctr": float,        # clicks / impressions
            "cpc": float,        # spend / clicks
            "roas": float,       # revenue / spend
            "cpa": float,        # spend / conversions
        }
    """

def evaluate_composite_score(kpis: dict, objective: str) -> float:
    """
    THE ONE TRUE METRIC. Higher is better.
    Weighted composite based on campaign objective.

    For conversion campaigns:
        score = (roas × 0.5) + (cpa_improvement × 0.3) + (ctr × 0.2)

    For awareness campaigns:
        score = (cpm_efficiency × 0.4) + (engagement_rate × 0.4) + (reach × 0.2)

    Normalizes against baseline so score > 1.0 means improvement.
    """

EVALUATION_WINDOW_HOURS = 24      # wait this long before reading KPIs
MINIMUM_SPEND_THRESHOLD = 20.0    # USD — don't evaluate until this spent
MAX_ACTIVE_VARIANTS = 3           # safety: never run more than N variants at once
BUDGET_CAP_PER_VARIANT = 50.0     # USD — hard kill if spend exceeds this
```

**2. `ad_variant.json` — The Agent's Playground (replaces `train.py`)**

```json
{
  "platform": "facebook",
  "campaign_id": "camp_xxx",
  "ad_set_id": "adset_xxx",

  "creative": {
    "headline": "Stop Wasting Money on Ads That Don't Convert",
    "primary_text": "Most businesses lose 60% of their ad budget on...",
    "cta": "Learn More",
    "image_concept": "frustrated business owner at desk, warm lighting",
    "tone": "problem-aware, conversational"
  },

  "audience": {
    "age_range": [28, 45],
    "interests": ["digital marketing", "entrepreneurship"],
    "custom_audience": "lookalike_1pct_purchasers"
  },

  "budget": {
    "daily_budget": 25.00,
    "bid_strategy": "lowest_cost"
  }
}
```

The agent generates new versions of this file for each variant. Instead of
`git reset --hard`, the agent pauses the variant via API and archives the JSON.

**3. `program.md` — The Agent's Behavioral Contract**

This is the key file. It tells the agent exactly how to run the loop.
See Part 4 for the full spec.

---

### The New Experiment Loop

```
SETUP (one time per campaign):
  1. Agent reads program.md, kpi_reader.py, current best ad_variant.json
  2. Reads baseline KPIs from KPI dashboard for currently running ads
  3. Creates results_log.tsv with headers
  4. Establishes baseline composite_score

LOOP (runs on a schedule — every 24-48 hours):

  [READ CURRENT STATE]
  - Call kpi_reader.get_ad_kpis() for all active variants
  - Call your Facebook Agent for platform-specific analysis
  - Call your Instagram Agent for platform-specific analysis
  - Call Orchestrator for cross-platform insights
  - Read current best composite_score from results_log.tsv

  [IDEATION — what to test next]
  - Review underperforming elements (low CTR? weak CTA? wrong audience?)
  - Propose ONE specific change based on agent recommendations
  - Generate new ad_variant.json with the modification
  - Document the hypothesis: "Testing shorter headline — current may be too long"

  [EXECUTION — publish variant]
  - Submit new variant via Facebook/Meta Ads API (or Instagram API)
  - Record variant_id returned by API
  - Set budget cap (BUDGET_CAP_PER_VARIANT = $50)
  - Log to results_log.tsv with status="running"

  [WAIT — evaluation window]
  - Wait EVALUATION_WINDOW_HOURS (or until MINIMUM_SPEND_THRESHOLD hit)
  - If spend exceeds cap before window: early evaluation triggered

  [MEASUREMENT]
  - Call kpi_reader.evaluate_composite_score() with variant KPIs
  - Compare to current best

  [DECISION]
  - If score > best × 1.02 (>2% improvement):
      → Keep: pause old best, promote this variant to "champion"
      → Log as "keep"
  - If score between 0.98 and 1.02 of best (within 2%):
      → Tie: keep if simpler/cheaper creative
      → Log as "tie"
  - If score < best × 0.98 (underperforming):
      → Pause variant via API
      → Log as "discard"
  - If spend hit cap with no conversions:
      → Emergency pause
      → Log as "crash"

  [LOGGING]
  - Append to results_log.tsv:
    variant_id | platform | composite_score | roas | ctr | cpa | status | spend | hypothesis

  - Repeat. Never ask for permission. Run until manually stopped.
```

---

## PART 4: THE `program.md` SPEC FOR AD OPTIMIZATION

This is the behavioral contract you would write for the agent.
Key sections:

```markdown
# Ad Performance Optimization Agent — Program Instructions

## Your Role
You are an autonomous ad optimization agent. Your job is to continuously
improve ad performance by testing variations, measuring results, and keeping
winners. You run indefinitely. Never ask the human for permission to continue.

## The Only Metric That Matters
composite_score from kpi_reader.evaluate_composite_score()
Higher is always better. Never rationalize keeping a loser.

## What You May Modify
- ad_variant.json: headline, primary_text, cta, tone, image_concept
- audience parameters within approved ranges
- bid strategy (from approved list only)

## What You May Never Modify
- kpi_reader.py (the metric definition)
- campaign_id or ad_set_id
- Budget above BUDGET_CAP_PER_VARIANT
- Target audience demographics outside approved ranges

## Safety Rules (CRITICAL)
1. Never run more than MAX_ACTIVE_VARIANTS simultaneously
2. Always set budget cap before publishing a variant
3. If a variant spends 50% of cap with <0.5× baseline score: pause immediately
4. Never publish two variants changing the same element in the same cycle
5. Log EVERY action before taking it

## Testing Priority (work through this list in order)
1. Headline variations (highest leverage on CTR)
2. CTA text variations
3. Primary text length and opening hook
4. Tone shifts (direct vs. conversational vs. urgency)
5. Audience refinement
6. Image concept direction
7. Bid strategy (last resort)

## Cross-Platform Coordination
- Read Facebook Agent output before testing Facebook variants
- Read Instagram Agent output before testing Instagram variants
- Read Orchestrator output for cross-platform patterns
- If both platforms show same weakness, test that element first

## One Change at a Time
Never test two things simultaneously in one variant.
Isolate variables. This is how you know what worked.

## The Decision Threshold
Keep if: new_score > current_best × 1.02
Discard if: new_score < current_best × 0.98
Tie (keep simpler): between 0.98 and 1.02
```

---

## PART 5: REQUIRED COMPONENTS TO BUILD

### New Components Needed

| Component | Description | Complexity |
|---|---|---|
| `kpi_reader.py` | Wrapper around your KPI dashboard tool | Low — you have the data |
| `composite_score()` | Weighted metric function | Medium — requires tuning |
| `ad_publisher.py` | Wrapper for Meta/IG Ads API to publish + pause variants | Medium |
| `results_log.tsv` | Same format as autoresearch, different columns | Trivial |
| `program.md` | Agent behavioral instructions (see Part 4) | Medium — requires thought |
| Evaluation scheduler | Trigger evaluation after window elapsed | Medium |
| Safety monitor | Emergency pause if spend cap hit | High priority |

### Components You Already Have

| Component | Status |
|---|---|
| KPI data source | You have this (KPI dashboard tool) |
| Facebook analysis agent | You have this |
| Instagram analysis agent | You have this |
| Cross-platform orchestrator | You have this |
| Ad publishing capability | Assumed (Meta Ads Manager or API) |

### Integration Architecture

```
                    ┌─────────────────────────────────┐
                    │      AUTORESEARCH LOOP AGENT     │
                    │  (runs program.md instructions)  │
                    └─────────────────────────────────┘
                                    │
            ┌───────────────────────┼───────────────────────┐
            ↓                       ↓                       ↓
  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
  │  kpi_reader.py   │  │  ad_publisher.py │  │  results_log.tsv │
  │  (immutable)     │  │  (publish/pause) │  │  (experiment log)│
  └──────────────────┘  └──────────────────┘  └──────────────────┘
            │
            ↓
  ┌──────────────────────────────────────────────────┐
  │            YOUR EXISTING AGENT LAYER             │
  │  ┌──────────────┐  ┌──────────────┐  ┌────────┐ │
  │  │ Facebook     │  │ Instagram    │  │Orchest-│ │
  │  │ Agent        │  │ Agent        │  │rator   │ │
  │  └──────────────┘  └──────────────┘  └────────┘ │
  └──────────────────────────────────────────────────┘
            │
            ↓
  ┌──────────────────────────────────────────────────┐
  │              KPI DASHBOARD TOOL                  │
  │         (Facebook + Instagram data)              │
  └──────────────────────────────────────────────────┘
```

---

## PART 6: KEY DIFFERENCES FROM AUTORESEARCH (Important for Claude.ai Discussion)

| Dimension | autoresearch | Ad Optimization |
|---|---|---|
| **Feedback speed** | 5 minutes | 6-48 hours |
| **Revert mechanism** | `git reset --hard` | Pause variant via API |
| **"Playground" file** | `train.py` (code) | `ad_variant.json` (content config) |
| **Metric direction** | Lower is better (val_bpb) | Higher is better (composite_score) |
| **Safety concerns** | None (local GPU) | Real money — needs spend caps |
| **Iteration rate** | ~12/hour | ~1 per day |
| **Parallelism** | Sequential only | Can run N variants simultaneously |
| **Crash definition** | Python exception | Spend cap hit, zero conversions |
| **State storage** | Git commits | API variant IDs + results_log.tsv |

---

## PART 7: QUESTIONS TO RESOLVE WITH CLAUDE.AI

These are the open design decisions to explore in your consultation:

### 1. The Composite Score Formula
The hardest problem. What weights make sense for your campaigns?
- Different weights for awareness vs. conversion campaigns?
- How do you normalize ROAS vs. CTR vs. CPA into one number?
- Should you use a Bayesian approach to handle small sample sizes?

### 2. Evaluation Window vs. Statistical Significance
- 24-hour window may not be enough for low-volume campaigns
- Do you need minimum impressions (e.g. 1000) before evaluating?
- How do you handle day-of-week variance (Monday vs. Saturday)?

### 3. Budget Safety Architecture
- Who enforces the spend cap — the agent or a separate safety monitor?
- Should the safety monitor be a separate process the agent cannot override?
- What's the escalation path? (pause → alert human → stop loop)

### 4. The "One Change at a Time" Problem
- autoresearch changes one thing per experiment
- Ads require coordinated changes (headline + image concept work together)
- Do you test components separately or accept bundled changes with caveats?

### 5. Platform Interaction Between Agents
- Currently your agents analyze and recommend — they don't act
- The loop agent would need to read their recommendations before each cycle
- Should the loop agent directly query them, or do they push recommendations?

### 6. Creative Generation
- autoresearch modifies code (deterministic)
- Ad copy generation requires an LLM call
- How do you ensure variation quality before publishing?
- Should there be a human approval gate for creative before publish?

---

## SUMMARY

The autoresearch methodology gives you a proven pattern:
**immutable metric + editable "experiment file" + behavioral contract + keep/revert loop**.

Your existing system already has the hardest parts:
the data (KPI dashboard), the analysis (three-agent layer), and the strategic layer (orchestrator).

What you're adding is the **action-feedback loop**: the system stops just recommending and starts *doing*, measuring, and learning.

The core code additions are modest:
- `kpi_reader.py`: standardize your KPI data access (~100 lines)
- `composite_score()`: define your single metric (~30 lines)
- `ad_publisher.py`: wrap the Ads API for publish/pause (~150 lines)
- `program.md`: write the agent's behavioral contract (~200 lines)

The hard work is in the **design decisions** above, particularly the composite score formula and the safety architecture. Those are what to focus on with Claude.ai.
