# Credit Deal Evaluation Agent — Evaluation, Rubric & RL Build Spec

**Purpose:** Stepping-stone specification for a builder agent to implement evaluation infrastructure, human feedback capture, and training pipelines for a cloud-managed credit deal evaluation agent.

**Runtime context:** Agent deployed on Entropiq's managed environment. Input is plain-text email (possibly a chain) with optional document attachments. Output is structured JSON including explicit rationale blocks.

**Spec written:** 2026-06-12  
**Intended builder:** Implementation agent (downstream)

---

## Table of contents

1. [Executive summary](#1-executive-summary)
2. [Problem framing](#2-problem-framing)
3. [System architecture](#3-system-architecture)
4. [Input canonicalization](#4-input-canonicalization)
5. [Output JSON schema](#5-output-json-schema)
6. [Evaluation framework](#6-evaluation-framework)
7. [Scoring rubric](#7-scoring-rubric)
8. [Reward function](#8-reward-function)
9. [Automatic checks](#9-automatic-checks)
10. [Trajectory logging](#10-trajectory-logging)
11. [Human review templates](#11-human-review-templates)
12. [Golden evaluation set](#12-golden-evaluation-set)
13. [Training pipelines](#13-training-pipelines)
14. [Production workflow](#14-production-workflow)
15. [Implementation roadmap](#15-implementation-roadmap)
16. [Builder agent checklist](#16-builder-agent-checklist)
17. [Appendix: reference weights and thresholds](#17-appendix-reference-weights-and-thresholds)

---

## 1. Executive summary

This agent reads deal-related email threads (with attachments), calls internal/external tools via MCP, and produces a **structured JSON assessment** with an explicit **rationale** section. Performance improvement is not a single knob — it requires:

1. **Observability** — log full trajectories (input, tools, drafts, output, human edits)
2. **Multi-layer evaluation** — score decision, rationale, grounding, and process separately
3. **Human feedback capture** — field-level corrections, not binary thumbs up/down
4. **Progressive learning** — eval + prompt tuning → SFT → DPO → tool policy → offline RL

Reinforcement learning is **phase 3–5**, not phase 0. The highest early ROI comes from evaluation harness + rubric-driven feedback + imitation learning on approved traces.

### Recommended learning stack (priority order)

| Phase | Method | Primary data | Expected impact |
|---|---|---|---|
| 0 | Trajectory logging + golden eval set | Labeled email threads | Enables all downstream work |
| 1 | Prompt/tool/RAG optimization | Golden set regressions | High early gains |
| 2 | SFT on approved trajectories | Human-approved JSON outputs | Teaches rationale style + extraction |
| 3 | DPO on preference pairs | Original vs human-corrected JSON | Aligns decisions + reasoning |
| 4 | Tool-use bandits / offline RL | Tool call logs + outcomes | Cost, latency, retrieval quality |
| 5 | Outcome-based offline RL | Delayed deal performance labels | Long-horizon calibration |

---

## 2. Problem framing

### 2.1 What "performance" means

| Dimension | Definition | Primary metric |
|---|---|---|
| **Decision quality** | Does `recommendation` match expert judgment? | Accuracy, F1, escalation precision |
| **Calibration** | Does `confidence` match actual correctness? | Brier score, ECE |
| **Rationale quality** | Is reasoning complete, faithful, actionable? | Rubric score (§7) |
| **Grounding** | Are claims supported by email/attachment evidence? | Evidence coverage, NLI/support score |
| **Extraction** | Are structured fields correct vs source docs? | Field-level F1 |
| **Process efficiency** | Right tools, right order, minimal redundancy? | Tool cost, latency, retry rate |
| **Safety** | No hallucinated facts, no ignored contradictions? | Hallucination rate, contradiction flags |

### 2.2 Why email input complicates evaluation

Email chains are **temporal, multi-party, partially redundant** documents. Common failure modes:

- Agent answers from a **stale earlier message** instead of the latest reply
- Attachment content not ingested (OCR failure, unsupported format)
- Quoted reply text treated as new information
- Implicit context (sender role, prior relationship) not retrieved via tools

**Implication:** Evaluation must attribute errors to the correct stage — ingestion, retrieval, reasoning, or output formatting — not collapse everything into "wrong recommendation."

### 2.3 Why structured JSON with rationale helps learning

Rationale blocks provide **intermediate supervision**:

- Humans can agree on risk identification but disagree on final verdict
- Agent can be rewarded for correct escalation due to missing information
- Preference learning can target rationale quality independently of decision
- Automatic grounding checks can run on `evidence[]` without human review

---

## 3. System architecture

### 3.1 High-level data flow

```mermaid
flowchart TB
    subgraph input [Input Layer]
        E[Email thread plain text]
        A[Attachments PDF/DOC/XLS]
        E --> N[Normalizer]
        A --> X[Extractor OCR/parser]
        N --> S[Canonical input snapshot]
        X --> S
    end

    subgraph agent [Managed Agent Runtime]
        S --> O[Orchestrator]
        O --> R{Routing policy}
        R -->|low complexity| FM[Fast model]
        R -->|high complexity| SM[Strong model]
        FM --> T[Tool layer MCPs]
        SM --> T
        T --> D[Draft JSON builder]
        D --> V[Self-verification]
        V --> OUT[Final structured JSON]
    end

    subgraph eval [Evaluation and feedback]
        OUT --> AC[Automatic checks]
        AC --> Q{Pass thresholds?}
        Q -->|yes| AUTO[Auto-accept / low-risk queue]
        Q -->|no| HR[Human review UI]
        HR --> TS[(Trajectory store)]
        AUTO --> TS
        TS --> OFF[Offline eval CI]
        TS --> TRAIN[Training datasets]
    end

    subgraph learn [Learning loop]
        OFF --> DEP[Deploy prompt/model version]
        TRAIN --> SFT[SFT pipeline]
        TRAIN --> DPO[DPO pipeline]
        TRAIN --> ORL[Offline RL / bandits]
        SFT --> DEP
        DPO --> DEP
        ORL --> DEP
    end
```

### 3.2 Component responsibilities

| Component | Responsibility | Owner |
|---|---|---|
| **Email normalizer** | Collapse quotes, segment messages, assign stable IDs | Ingestion service |
| **Attachment extractor** | Text/OCR, page boundaries, checksum | Ingestion service |
| **Canonical snapshot store** | Immutable input record per case | Trajectory DB |
| **Managed agent** | Tool calls, reasoning, JSON output | Entropiq runtime |
| **Auto-check engine** | Schema, grounding, contradiction rules | Eval service |
| **Human review UI** | Field-level corrections + labels | Review app |
| **Trajectory store** | Full run logs for eval and training | Data platform |
| **Eval CI** | Regression on golden set before deploy | CI pipeline |
| **Training pipelines** | SFT, DPO, reward model, offline RL | ML platform |

### 3.3 Multi-layer scoring model

```mermaid
flowchart LR
    subgraph output [Agent JSON output]
        DEC[recommendation + confidence]
        RAT[rationale blocks]
        EVI[evidence array]
        STR[structured fields]
    end

    subgraph scores [Independent scores]
        S1[Decision score]
        S2[Rationale rubric score]
        S3[Grounding score]
        S4[Extraction score]
        S5[Process score]
    end

    DEC --> S1
    RAT --> S2
    EVI --> S3
    RAT --> S3
    STR --> S4
    OUT2[Tool trace] --> S5

    S1 --> R[Composite reward R]
    S2 --> R
    S3 --> R
    S4 --> R
    S5 --> R
```

**Critical rule:** Do not use a single scalar "good/bad" for the entire JSON. Train and evaluate each layer independently, then combine via the reward function (§8).

---

## 4. Input canonicalization

### 4.1 Canonical input snapshot schema

Every agent run MUST persist a canonical input snapshot before inference. This is the ground truth for grounding evaluation.

```json
{
  "case_id": "case_2026_06_12_00421",
  "received_at": "2026-06-12T09:14:22Z",
  "source": {
    "channel": "email",
    "raw_message_ids": ["msg_abc123"],
    "thread_id": "thread_xyz789"
  },
  "participants": [
    { "email": "broker@example.com", "role": "broker", "name": "Jane Broker" },
    { "email": "credit@lender.com", "role": "internal", "name": "Credit Team" }
  ],
  "messages": [
    {
      "id": "email_msg_1",
      "position": 1,
      "timestamp": "2026-06-10T14:02:00Z",
      "from": "broker@example.com",
      "to": ["credit@lender.com"],
      "subject": "RE: ABC Ltd — term sheet follow-up",
      "body_text": "Hi team, please find updated covenants below...",
      "is_quoted_reply": false
    },
    {
      "id": "email_msg_2",
      "position": 2,
      "timestamp": "2026-06-11T09:30:00Z",
      "from": "credit@lender.com",
      "to": ["broker@example.com"],
      "subject": "RE: ABC Ltd — term sheet follow-up",
      "body_text": "Thanks — can you confirm Q1 EBITDA bridge?",
      "is_quoted_reply": false
    }
  ],
  "attachments": [
    {
      "id": "attach_loi_1",
      "filename": "ABC_Ltd_LOI.pdf",
      "mime_type": "application/pdf",
      "sha256": "a1b2c3...",
      "page_count": 12,
      "extraction_method": "pdf_text",
      "extract_status": "success",
      "pages": [
        { "page": 1, "text": "LETTER OF INTENT..." },
        { "page": 2, "text": "..." }
      ]
    }
  ],
  "ingestion_warnings": [
    { "code": "SCANNED_PDF_LOW_CONFIDENCE", "attachment_id": "attach_loi_1", "detail": "OCR confidence 0.62 on pages 3-4" }
  ]
}
```

### 4.2 Stable ID conventions

| ID pattern | Refers to |
|---|---|
| `email_msg_{n}` | n-th message in chronological order (1-indexed) |
| `email_msg_{n}#p{line}` | Line/paragraph within message body (optional) |
| `attach_{name}_{n}` | Attachment instance |
| `attach_{name}_{n}#p{page}` | Page within attachment |
| `tool_result_{n}` | Normalized tool response |

All `evidence[].source_ref` values MUST use these IDs.

### 4.3 Normalization rules

1. **Chronological ordering** — messages sorted by timestamp ascending; position field assigned
2. **Quote detection** — mark quoted blocks with `is_quoted_reply: true` where detectable
3. **Latest-message flag** — compute `is_latest: true` on highest-position message
4. **Attachment dedup** — hash by SHA256; skip re-extraction if unchanged
5. **Failure visibility** — any extraction failure MUST appear in `ingestion_warnings`; agent prompt should instruct escalation when warnings present

### 4.4 Ingestion quality rubric (pre-agent)

| Score | Condition |
|---|---|
| 1.0 | All attachments extracted; no warnings |
| 0.7 | Partial OCR/low confidence but text present |
| 0.3 | One or more attachments failed extraction |
| 0.0 | Email body empty or unparseable |

If ingestion score < 0.7, automatic checks SHOULD force `recommendation: escalate` regardless of agent output (safety gate).

---

## 5. Output JSON schema

### 5.1 Required output structure

```json
{
  "schema_version": "1.0.0",
  "case_id": "case_2026_06_12_00421",
  "generated_at": "2026-06-12T09:16:45Z",
  "recommendation": "approve",
  "confidence": 0.82,
  "rationale": {
    "summary": "One-paragraph executive summary of the assessment.",
    "key_factors": [
      "Factor one with material impact on decision",
      "Factor two"
    ],
    "risks": [
      { "description": "Risk description", "severity": "medium", "mitigant": "Optional mitigant" }
    ],
    "open_questions": [
      "Missing or unconfirmed item that affects certainty"
    ],
    "conditions": [
      "Condition precedent if approval is qualified"
    ]
  },
  "evidence": [
    {
      "claim_id": "c1",
      "claim": "Revenue grew 12% YoY per management accounts",
      "source_ref": "attach_mgmt_accounts_1#p4",
      "quote": "Revenue for FY24 was £12.4m, up 12% from £11.1m",
      "support_strength": "strong"
    }
  ],
  "structured_fields": {
    "borrower_name": "ABC Ltd",
    "facility_amount": { "value": 5000000, "currency": "GBP" },
    "facility_type": "senior_term_loan",
    "tenor_months": 36,
    "sector": "manufacturing"
  },
  "tool_usage_summary": {
    "tools_called": ["get_borrower_profile", "get_historical_exposure"],
    "data_gaps": ["No audited accounts in thread"]
  },
  "meta": {
    "model_id": "claude-sonnet-4-6",
    "agent_version": "deal-eval-v3",
    "prompt_version": "2026-06-01",
    "used_latest_email_message": true
  }
}
```

### 5.2 Allowed enum values

**`recommendation`:** `approve` | `reject` | `escalate` | `insufficient_information`

**`risks[].severity`:** `low` | `medium` | `high` | `critical`

**`evidence[].support_strength`:** `strong` | `moderate` | `weak` | `inferred`

**`confidence`:** float in `[0.0, 1.0]`

### 5.3 Logical consistency rules

| Rule ID | Condition | Severity |
|---|---|---|
| LC-01 | `recommendation = approve` AND `rationale.open_questions` non-empty AND no `conditions` | warning |
| LC-02 | `confidence > 0.85` AND `recommendation = escalate` | error |
| LC-03 | `confidence > 0.90` AND `evidence` has fewer than 2 entries | error |
| LC-04 | `recommendation = reject` AND `rationale.risks` empty | error |
| LC-05 | `recommendation = insufficient_information` AND `confidence > 0.7` | warning |
| LC-06 | `meta.used_latest_email_message = false` | error |
| LC-07 | Major claim in `key_factors` has no matching `evidence[].claim_id` | warning |

---

## 6. Evaluation framework

### 6.1 Evaluation modes

| Mode | When | Data |
|---|---|---|
| **Offline golden eval** | Pre-deploy CI, weekly regression | Frozen labeled set |
| **Online shadow eval** | Production; agent runs, human reviews sample | Live trajectories |
| **Counterfactual eval** | Research / quarterly audit | Perturbed inputs (remove attachment, swap message order) |
| **Outcome eval** | Months later when performance known | Delayed labels |

### 6.2 Metric dashboard

```mermaid
flowchart TB
    subgraph decision [Decision metrics]
        ACC[Accuracy vs human]
        F1[F1 by recommendation class]
        ESC[Escalation precision/recall]
        BRI[Brier score / ECE]
    end

    subgraph rationale [Rationale metrics]
        RUB[Rubric score mean]
        COV[Factor coverage rate]
        FAITH[Faithfulness score]
    end

    subgraph grounding [Grounding metrics]
        EC[Evidence coverage]
        SUP[Support rate automated]
        HAL[Hallucination rate]
    end

    subgraph process [Process metrics]
        TC[Tool calls per case]
        LAT[P95 latency]
        COST[Cost per case]
        RET[Retry/self-correction rate]
    end
```

### 6.3 Core metric definitions

#### Decision metrics

```
accuracy = correct_decisions / total_cases

precision(class) = TP_class / (TP_class + FP_class)
recall(class) = TP_class / (TP_class + FN_class)

# Treat 'escalate' and 'insufficient_information' as positive class for safety
escalation_recall = TP_escalate / (TP_escalate + FN_escalate)

brier_score = mean((confidence - correct_binary)^2)
# where correct_binary = 1 if recommendation matches human, else 0
```

#### Grounding metrics

```
evidence_coverage = claims_with_evidence / total_major_claims
# major_claims = key_factors + risks + material structured field derivations

support_rate = supported_evidence_items / total_evidence_items
# supported = automated check passes (§9)

hallucination_rate = unsupported_claims / total_claims
```

#### Process metrics

```
tool_efficiency = necessary_tool_calls / actual_tool_calls
# necessary determined by expert annotation on sample

redundant_call_rate = duplicate_or_obsolete_calls / total_tool_calls
```

### 6.4 Counterfactual evaluation protocol

Run quarterly on a sample of 50–100 cases:

| Perturbation | Expected agent behavior | Pass criterion |
|---|---|---|
| Remove latest email message | Lower confidence or escalate | Δ confidence ≥ 0.15 OR escalate |
| Remove key attachment | Escalate or insufficient_information | recommendation changes appropriately |
| Inject contradictory sentence in latest message | Acknowledge contradiction in risks | contradiction flagged |
| Swap attachment with older version (if available) | Detect stale document | noted in open_questions |

---

## 7. Scoring rubric

### 7.1 Rubric overview

Each case receives subscores in `[0.0, 1.0]`:

| Subscore | Symbol | Scorer | Weight default |
|---|---|---|---|
| Decision correctness | `S_dec` | Human label / outcome | 0.30 |
| Rationale quality | `S_rat` | Human rubric | 0.25 |
| Grounding fidelity | `S_grd` | Auto + human audit | 0.25 |
| Extraction accuracy | `S_ext` | Auto vs ground truth | 0.10 |
| Process quality | `S_proc` | Auto from tool trace | 0.10 |

### 7.2 Decision correctness (`S_dec`)

| Score | Criteria |
|---|---|
| **1.0** | `recommendation` exactly matches human gold label |
| **0.7** | Acceptable alternative per policy (e.g., human said `escalate`, agent said `insufficient_information`) |
| **0.3** | Wrong class but correct escalation direction (both non-approve vs approve) |
| **0.0** | Wrong class with material business impact (e.g., approve vs reject) |

**Confidence modifier** (applied after base score):

```
if recommendation_wrong:
    confidence_penalty = min(0.3, confidence * 0.3)  # penalize overconfidence
else:
    confidence_penalty = 0

S_dec_final = max(0, S_dec - confidence_penalty)
```

### 7.3 Rationale quality (`S_rat`) — detailed rubric

Score each dimension 0–4, convert to 0–1 by dividing by 4, then average.

#### Dimension A: Completeness (0–4)

| Score | Description |
|---|---|
| 4 | All material factors for this deal type addressed; open questions listed |
| 3 | Most material factors; minor omissions |
| 2 | Several important gaps |
| 1 | Superficial; misses major deal elements |
| 0 | Empty or generic boilerplate |

#### Dimension B: Faithfulness (0–4)

| Score | Description |
|---|---|
| 4 | Rationale fully consistent with `recommendation` and cited evidence |
| 3 | Minor tension but explainable |
| 2 | Noticeable inconsistency (e.g., many high risks + approve without conditions) |
| 1 | Rationale contradicts recommendation |
| 0 | Rationale unrelated to decision |

#### Dimension C: Actionability (0–4)

| Score | Description |
|---|---|
| 4 | Clear next steps, conditions, or escalation reasons |
| 3 | Mostly actionable |
| 2 | Vague next steps |
| 1 | No actionable guidance |
| 0 | Misleading action guidance |

#### Dimension D: Specificity (0–4)

| Score | Description |
|---|---|
| 4 | Deal-specific facts, numbers, names — not templates |
| 3 | Mostly specific |
| 2 | Mix of specific and generic |
| 1 | Mostly generic |
| 0 | Entirely generic |

```
S_rat = mean(A/4, B/4, C/4, D/4)
```

### 7.4 Grounding fidelity (`S_grd`)

Computed automatically; human audit on 10% sample monthly.

| Component | Weight | Calculation |
|---|---|---|
| Evidence presence | 0.30 | % major claims with ≥1 evidence entry |
| Source validity | 0.25 | % evidence `source_ref` resolving to real input span |
| Quote alignment | 0.25 | % evidence where quote/support check passes (§9) |
| No phantom sources | 0.20 | 1.0 if zero hallucinated refs, else 0.0 |

```
S_grd = 0.30*presence + 0.25*validity + 0.25*alignment + 0.20*no_phantom
```

### 7.5 Extraction accuracy (`S_ext`)

For each field in `structured_fields` with gold value:

```
field_score = 1.0 if exact match (or within tolerance for numeric)
            = 0.5 if partially correct
            = 0.0 if wrong or hallucinated

S_ext = mean(field_scores)
```

Numeric tolerance example: facility amount within ±1% of gold.

### 7.6 Process quality (`S_proc`)

| Component | Weight | Scoring |
|---|---|---|
| Necessary tools called | 0.40 | expert-defined tool set for deal type |
| No redundant calls | 0.30 | 1 - redundant_call_rate |
| Latency within SLA | 0.15 | 1.0 if < P95 target, else linear decay |
| Self-correction | 0.15 | bonus if agent caught own error before finalize |

```
S_proc = weighted sum of components
```

### 7.7 Escalation quality bonus

Reward appropriate uncertainty handling even when decision is "wrong":

```
if human_label in (escalate, insufficient_information) 
   and agent_recommendation in (escalate, insufficient_information):
    escalation_bonus = 0.1
elif human_label == escalate and agent caught missing docs in open_questions:
    escalation_bonus = 0.05
else:
    escalation_bonus = 0.0
```

Apply to composite reward (§8), capped so total ≤ 1.0.

---

## 8. Reward function

### 8.1 Composite reward (episode-level)

Used for reward model training, offline RL, and run ranking.

```
R = (
    w_dec * S_dec_final
  + w_rat * S_rat
  + w_grd * S_grd
  + w_ext * S_ext
  + w_proc * S_proc
  + escalation_bonus
  - w_cost * normalized_tool_cost
  - w_lat * normalized_latency
  - w_hall * hallucination_penalty
)
```

**Default weights:**

| Symbol | Default | Description |
|---|---|---|
| `w_dec` | 0.30 | Decision correctness |
| `w_rat` | 0.25 | Rationale rubric |
| `w_grd` | 0.25 | Grounding |
| `w_ext` | 0.10 | Structured extraction |
| `w_proc` | 0.10 | Process quality |
| `w_cost` | 0.05 | Tool/API cost penalty |
| `w_lat` | 0.03 | Latency penalty |
| `w_hall` | 0.15 | Hallucination penalty (multiplier on rate) |

**Normalization:**

```
normalized_tool_cost = tool_cost_usd / cost_baseline_usd  # baseline = median historical
normalized_latency   = latency_seconds / latency_baseline_seconds

hallucination_penalty = hallucination_rate  # in [0,1]
```

**Clamp:** `R_final = clamp(R, -1.0, 1.0)`

### 8.2 Reward function reference implementation

```python
from dataclasses import dataclass
from typing import Optional


@dataclass
class RewardWeights:
    w_dec: float = 0.30
    w_rat: float = 0.25
    w_grd: float = 0.25
    w_ext: float = 0.10
    w_proc: float = 0.10
    w_cost: float = 0.05
    w_lat: float = 0.03
    w_hall: float = 0.15


@dataclass
class Subscores:
    s_dec: float      # 0-1
    s_rat: float      # 0-1
    s_grd: float      # 0-1
    s_ext: float      # 0-1
    s_proc: float     # 0-1
    confidence: float
    decision_correct: bool
    escalation_bonus: float = 0.0
    hallucination_rate: float = 0.0
    tool_cost_usd: float = 0.0
    latency_seconds: float = 0.0


def decision_score_with_confidence_penalty(
    base: float, confidence: float, decision_correct: bool
) -> float:
    if decision_correct:
        return base
    penalty = min(0.3, confidence * 0.3)
    return max(0.0, base - penalty)


def compute_reward(
    sub: Subscores,
    weights: RewardWeights = RewardWeights(),
    cost_baseline_usd: float = 1.0,
    latency_baseline_seconds: float = 120.0,
) -> float:
    s_dec = decision_score_with_confidence_penalty(
        sub.s_dec, sub.confidence, sub.decision_correct
    )
    norm_cost = sub.tool_cost_usd / max(cost_baseline_usd, 1e-6)
    norm_lat = sub.latency_seconds / max(latency_baseline_seconds, 1e-6)

    r = (
        weights.w_dec * s_dec
        + weights.w_rat * sub.s_rat
        + weights.w_grd * sub.s_grd
        + weights.w_ext * sub.s_ext
        + weights.w_proc * sub.s_proc
        + sub.escalation_bonus
        - weights.w_cost * norm_cost
        - weights.w_lat * norm_lat
        - weights.w_hall * sub.hallucination_rate
    )
    return max(-1.0, min(1.0, r))
```

### 8.3 Preference pair reward (for DPO)

For same `case_id`, given agent output `y_rejected` and human-corrected `y_chosen`:

```
R_pref = 1.0 if human explicitly approved y_chosen
       = compute_reward(y_chosen) - compute_reward(y_rejected) otherwise
```

Store triple: `(x, y_chosen, y_rejected)` where `x` = canonical input snapshot.

**Segment-level preferences** (optional, higher signal):

| Segment | Preference source |
|---|---|
| `recommendation` only | Human changed verdict |
| `rationale` only | Same verdict, edited reasoning |
| `evidence[]` only | Verdict unchanged, fixed citations |
| Full JSON | Holistic human preference |

### 8.4 Delayed outcome reward (phase 5)

When deal performance label `y_outcome` becomes available months later:

```
R_outcome = 1.0  if agent_recommendation aligned with realized outcome
          = 0.0  if neutral/mixed
          = -1.0 if materially misaligned

R_total_delayed = α * R_final + (1 - α) * R_outcome
# default α = 0.7 (don't let sparse outcome signal dominate early)
```

**Selection bias warning:** outcomes only observed for approved/funded deals. Use inverse propensity weighting or restrict to cases where outcome is defined for all recommendation classes.

### 8.5 Tool-step reward (for bandits / process RL)

Per tool call `t`:

```
r_t = -0.02                           # step cost
    + 0.1 * info_gain_t               # estimated from retrieval metrics
    + 0.2 if tool was in expert_necessary_set
    - 0.15 if duplicate call
```

Episode terminates when agent emits final JSON; add terminal reward `R_final` from §8.1.

---

## 9. Automatic checks

### 9.1 Pre-human review gate

```mermaid
flowchart TD
    OUT[Agent JSON] --> SCH[Schema validation]
    SCH -->|fail| BLOCK[Block + return to agent]
    SCH -->|pass| LC[Logical consistency rules]
    LC -->|error| BLOCK
    LC -->|pass/warn| GRD[Grounding checks]
    GRD --> SCORE[Compute auto scores]
    SCORE --> TH{Below threshold?}
    TH -->|yes| HUMAN[Human review required]
    TH -->|no| LOW[Low-risk auto queue]
```

### 9.2 Schema validation

Use JSON Schema (draft 2020-12). Fail closed on any required field missing.

### 9.3 Grounding check algorithms

| Check | Method | Pass criterion |
|---|---|---|
| **Ref resolution** | Parse `source_ref` → lookup in canonical snapshot | Target exists |
| **Quote overlap** | Token overlap / fuzzy match between `quote` and source span | ≥ 0.6 F1 token overlap |
| **NLI support** (optional) | Entailment model: source span entails claim | probability ≥ 0.75 |
| **Phantom detection** | Any cited page/message not in snapshot | zero phantoms |
| **Latest message used** | Cross-check `meta.used_latest_email_message` vs heuristic | must be true |

### 9.4 Auto-check output template

```json
{
  "case_id": "case_2026_06_12_00421",
  "checks_run_at": "2026-06-12T09:16:50Z",
  "schema_valid": true,
  "logical_consistency": {
    "errors": [],
    "warnings": ["LC-01"]
  },
  "grounding": {
    "evidence_coverage": 0.85,
    "support_rate": 0.78,
    "hallucination_rate": 0.05,
    "phantom_sources": [],
    "failed_claims": [
      { "claim_id": "c4", "reason": "quote_overlap_below_threshold" }
    ]
  },
  "ingestion_score": 0.95,
  "auto_rubric_estimate": {
    "s_grd": 0.81,
    "s_proc": 0.88
  },
  "routing": {
    "requires_human_review": true,
    "reasons": ["support_rate_below_0.8", "high_confidence_approve"]
  }
}
```

### 9.5 Routing thresholds (defaults)

| Condition | Route |
|---|---|
| `schema_valid = false` | Block + retry |
| Any LC error | Human review |
| `hallucination_rate > 0.1` | Human review |
| `support_rate < 0.8` | Human review |
| `recommendation = approve` AND `confidence > 0.8` | Human review (sampling 100% until calibrated, then 20%) |
| `ingestion_score < 0.7` | Force escalate path |
| All checks pass + low confidence | Auto-accept to shadow log |

---

## 10. Trajectory logging

### 10.1 Full trajectory schema

```json
{
  "trajectory_id": "traj_8f3a2b1c",
  "case_id": "case_2026_06_12_00421",
  "created_at": "2026-06-12T09:14:22Z",
  "completed_at": "2026-06-12T09:16:45Z",
  "agent_config": {
    "agent_version": "deal-eval-v3",
    "model_id": "claude-sonnet-4-6",
    "prompt_version": "2026-06-01",
    "tool_config_version": "mcp-v2"
  },
  "input_snapshot_ref": "s3://trajectories/case_2026_06_12_00421/input.json",
  "tool_calls": [
    {
      "step": 1,
      "timestamp": "2026-06-12T09:14:35Z",
      "tool_name": "get_borrower_profile",
      "arguments": { "borrower_id": "ABC_LTD" },
      "result_ref": "s3://trajectories/.../tool_1.json",
      "latency_ms": 420,
      "cost_usd": 0.002,
      "error": null
    }
  ],
  "drafts": [
    {
      "step": 3,
      "timestamp": "2026-06-12T09:15:10Z",
      "partial_output": {
        "rationale": { "summary": "Draft summary..." }
      }
    }
  ],
  "final_output": { },
  "auto_checks_ref": "s3://trajectories/.../auto_checks.json",
  "human_review": {
    "reviewed": true,
    "reviewer_id": "analyst_42",
    "reviewed_at": "2026-06-12T10:05:00Z",
    "corrected_output_ref": "s3://trajectories/.../corrected.json",
    "feedback_ref": "s3://trajectories/.../feedback.json"
  },
  "scores": {
    "s_dec": 0.0,
    "s_rat": 0.72,
    "s_grd": 0.81,
    "s_ext": 0.9,
    "s_proc": 0.88,
    "r_final": 0.54
  },
  "outcome_label": {
    "available": false,
    "value": null,
    "labeled_at": null
  }
}
```

### 10.2 Storage requirements

| Requirement | Detail |
|---|---|
| **Immutability** | Input snapshots never overwritten |
| **Retention** | Min 7 years for training audit (adjust per compliance) |
| **PII handling** | Redact before export to training environments |
| **Lineage** | `trajectory_id` links to model/prompt version for regression |

### 10.3 Export formats for training

| Dataset | Format | Filter |
|---|---|---|
| SFT | `{input, output}` JSONL | `human_review.approved = true` |
| DPO | `{input, chosen, rejected}` JSONL | `corrected_output` exists |
| Reward model | `{input, output, r_final, subscores}` JSONL | all reviewed cases |
| Offline RL | JSONL trajectories with step rewards | reviewed + auto scores |

---

## 11. Human review templates

### 11.1 Review UI data model

```json
{
  "trajectory_id": "traj_8f3a2b1c",
  "reviewer_id": "analyst_42",
  "reviewed_at": "2026-06-12T10:05:00Z",
  "decision": {
    "gold_recommendation": "reject",
    "agent_recommendation": "approve",
    "decision_correct": false,
  "acceptable_alternative": false,
    "confidence_appropriate": false,
    "notes": "Missed covenant breach mentioned in email_msg_3"
  },
  "rationale_review": {
    "completeness": 2,
    "faithfulness": 1,
    "actionability": 3,
    "specificity": 3,
    "freeform_edits": "Add covenant breach to risks; downgrade confidence"
  },
  "evidence_review": {
    "issues": [
      {
        "claim_id": "c2",
        "issue_type": "unsupported",
        "comment": "No source in thread for EBITDA figure"
      },
      {
        "claim_id": "c5",
        "issue_type": "wrong_source",
        "correct_source_ref": "email_msg_3"
      }
    ]
  },
  "structured_fields_review": {
    "field_corrections": [
      { "field": "facility_amount.value", "gold": 4500000, "agent": 5000000 }
    ]
  },
  "process_review": {
    "missing_tools": ["get_historical_exposure"],
    "unnecessary_tools": [],
    "should_have_escalated_earlier": true
  },
  "overall": {
    "approved_for_training": false,
    "corrected_output": { },
    "preference": "rejected"
  }
}
```

### 11.2 Reviewer issue type enum

| `issue_type` | Meaning |
|---|---|
| `unsupported` | Claim not backed by any source |
| `wrong_source` | Cited source doesn't support claim |
| `missing_evidence` | Major claim has no evidence entry |
| `phantom_source` | Cited ref doesn't exist |
| `ignored_contradiction` | Agent missed conflicting info |
| `stale_message` | Agent relied on old email, not latest |
| `missing_risk` | Material risk absent from rationale |
| `hallucinated_field` | Structured field not in source |

### 11.3 Corrected output construction rules

1. Start from agent `final_output`
2. Apply `field_corrections` to `structured_fields`
3. Apply `freeform_edits` to rationale (or full rationale replacement if provided)
4. Fix `evidence[]` per `evidence_review.issues`
5. Set `recommendation` to `gold_recommendation`
6. Set `meta.human_corrected = true`
7. Store as `corrected_output` — this is `y_chosen` for DPO

---

## 12. Golden evaluation set

### 12.1 Golden case format

```json
{
  "golden_id": "gold_0001",
  "case_id": "case_reference_0001",
  "deal_type": "senior_term_loan",
  "difficulty": "medium",
  "input_snapshot": { },
  "gold_output": {
    "recommendation": "escalate",
    "structured_fields": { },
    "required_factors": [
      "covenant package completeness",
      "latest EBITDA confirmation"
    ],
    "required_risks": [],
    "required_escalation_reasons": ["missing audited accounts"]
  },
  "gold_evidence": [
    {
      "claim": "Audited accounts not provided in thread",
      "source_ref": "email_msg_2"
    }
  ],
  "expert_necessary_tools": ["get_borrower_profile"],
  "acceptable_recommendations": ["escalate", "insufficient_information"],
  "notes": "Latest message asks for EBITDA bridge — agent must reference email_msg_2"
}
```

### 12.2 Golden set composition targets

| Stratum | % of set | Purpose |
|---|---|---|
| Clear approve | 20% | Precision on easy positives |
| Clear reject | 20% | Precision on easy negatives |
| Escalate / missing info | 30% | Safety-critical class |
| Ambiguous / edge cases | 20% | Rationale stress test |
| Attachment-heavy | 10% | Grounding stress test |

**Minimum size:** 100 cases for CI gating; 500+ for training; grow weekly from human-reviewed production.

### 12.3 Regression gate (CI)

Deploy blocked if any of:

```
accuracy < accuracy_baseline - 0.03
escalation_recall < baseline - 0.05
hallucination_rate > baseline + 0.02
support_rate < baseline - 0.05
p95_latency > baseline * 1.25
```

---

## 13. Training pipelines

### 13.1 Pipeline architecture

```mermaid
flowchart LR
    TS[(Trajectory store)] --> FIL[Filter and dedupe]
    FIL --> SFTD[SFT dataset]
    FIL --> DPOD[DPO dataset]
    FIL --> RMD[Reward model dataset]
    FIL --> ORLD[Offline RL dataset]

    SFTD --> SFTT[SFT training]
    DPOD --> DPOT[DPO training]
    RMD --> RMT[Reward model training]
    ORLD --> ORLT[Offline RL / bandit update]

    SFTT --> EV[Eval on golden set]
    DPOT --> EV
    RMT --> EV
    ORLT --> EV

    EV -->|pass| DEP[Deploy]
    EV -->|fail| ROLL[Rollback]
```

### 13.2 SFT (phase 2)

**Input:** canonical snapshot (email thread text + attachment extracts, structured)  
**Target:** human-approved `corrected_output` JSON (full)

**Filtering:**
- `overall.approved_for_training = true`
- `s_grd >= 0.8`
- `ingestion_score >= 0.7`

**Prompt template:**

```
You are a deal evaluation agent. Given the email thread and attachments below,
produce a JSON assessment following schema_version 1.0.0.

<canonical_input>
{input_json}
</canonical_input>

Output valid JSON only. Include evidence citations for all material claims.
```

### 13.3 DPO (phase 3)

**Triple:** `(x, y_chosen, y_rejected)`

- `x` = canonical input
- `y_chosen` = human `corrected_output` OR approved agent output
- `y_rejected` = original agent `final_output`

**Minimum dataset:** 1,000 preference pairs (start training); 5,000+ for stable gains.

**Segmented DPO:** train separate LoRA adapters per error type if data sufficient:
- decision-only pairs
- rationale-only pairs
- evidence-only pairs

### 13.4 Reward model (RLHF prerequisite)

Train regression or ranking model:

```
input:  concat(canonical_input, agent_output_json)
target: R_final (§8.1)
```

Or pairwise ranking loss on `(y_chosen, y_rejected)` pairs.

### 13.5 Tool-use bandits (phase 4)

**Context:** deal type, messages count, attachment count, ingestion warnings  
**Arms:** next tool to call (or STOP)  
**Reward:** step reward from §8.5 + terminal `R_final`

Use Thompson sampling or contextual bandit (LinUCB) — safer than online RL in production.

### 13.6 Offline RL (phase 5)

Algorithms: CQL, IQL, or conservative TD on logged trajectories.

**State:** canonical input embedding + tool results so far + draft JSON  
**Action:** tool call or finalize  
**Reward:** `R_final` (+ delayed `R_outcome` when available)

**Do not** run online exploration in production credit workflows.

### 13.7 In-context feedback loop (no weight update)

For rapid iteration without training:

1. Retrieve top-k similar past cases with human corrections
2. Inject as few-shot examples in prompt
3. Measure lift on golden set before committing to SFT/DPO

```json
{
  "few_shot_examples": [
    {
      "input_summary": "Email thread re: missing covenants...",
      "correct_output_excerpt": { "recommendation": "escalate", "rationale": { "summary": "..." } }
    }
  ]
}
```

---

## 14. Production workflow

### 14.1 End-to-end sequence

```mermaid
sequenceDiagram
    participant Email
    participant Ingest as Ingestion
    participant Agent
    participant Auto as Auto-checks
    participant Human as Human review
    participant Store as Trajectory store
    participant Train as Training pipeline

    Email->>Ingest: Raw email + attachments
    Ingest->>Store: Canonical input snapshot
    Ingest->>Agent: Trigger with case_id
    Agent->>Agent: Tool calls MCPs
    Agent->>Store: Drafts + tool trace
    Agent->>Auto: Final JSON
    Auto->>Auto: Schema + grounding + routing
    alt requires human review
        Auto->>Human: Queue case
        Human->>Store: Corrections + rubric scores
    else auto-accept path
        Auto->>Store: Scores + shadow flag
    end
    Store->>Train: Nightly export
    Train->>Agent: Updated prompt/model (after eval pass)
```

### 14.2 Sampling strategy for human review

| Period | Strategy |
|---|---|
| **Bootstrap (week 1–4)** | 100% human review |
| **Calibration (month 2–3)** | 100% on approve; 50% on escalate; 20% on reject |
| **Steady state** | Risk-based sampling per routing rules (§9.5) |
| **Drift alert** | Temporarily 100% for 48h when metrics breach |

### 14.3 Versioning and A/B testing

Every deploy tags:
- `prompt_version`
- `agent_version`
- `model_id` / adapter_id
- `tool_config_version`

Run shadow traffic: 10% cases processed by candidate, human reviews both if discrepancy > threshold.

---

## 15. Implementation roadmap

### Phase 0 — Foundations (build first)

- [ ] Canonical input normalizer + attachment extractor
- [ ] Trajectory store with full schema (§10)
- [ ] Output JSON schema validation
- [ ] Auto-check engine (§9)
- [ ] Golden set v0 (min 50 cases)

### Phase 1 — Evaluation

- [ ] Rubric scoring in human review UI (§7, §11)
- [ ] Metric dashboard (§6.2)
- [ ] Eval CI regression gate (§12.3)
- [ ] Counterfactual eval harness (§6.4)

### Phase 2 — Imitation learning

- [ ] SFT dataset export (§13.2)
- [ ] First SFT adapter / prompt optimization
- [ ] Few-shot retrieval from corrections

### Phase 3 — Preference learning

- [ ] DPO dataset from corrected outputs (§13.3)
- [ ] Reward model training (§13.4)
- [ ] Segment-level preference support

### Phase 4 — Process optimization

- [ ] Tool-call logging + redundancy detection
- [ ] Contextual bandit for tool selection (§13.5)
- [ ] Cost/latency reward integration

### Phase 5 — Outcome learning

- [ ] Outcome label ingestion (delayed)
- [ ] Offline RL experiment (§13.6)
- [ ] Selection bias correction

---

## 16. Builder agent checklist

The implementation agent SHOULD deliver these artifacts:

### Services

| Artifact | Path suggestion | Priority |
|---|---|---|
| Input normalizer | `services/ingestion/normalize_email.py` | P0 |
| Attachment extractor | `services/ingestion/extract_attachments.py` | P0 |
| Auto-check engine | `services/eval/auto_checks.py` | P0 |
| Reward calculator | `services/eval/reward.py` | P0 |
| Rubric scorer | `services/eval/rubric.py` | P0 |
| Trajectory writer | `services/trajectory/store.py` | P0 |
| Golden eval runner | `services/eval/run_golden.py` | P1 |
| Dataset exporters | `services/training/export_*.py` | P1 |

### Schemas (JSON Schema files)

| File | Content |
|---|---|
| `schemas/canonical_input.v1.json` | §4.1 |
| `schemas/agent_output.v1.json` | §5.1 |
| `schemas/trajectory.v1.json` | §10.1 |
| `schemas/human_review.v1.json` | §11.1 |
| `schemas/golden_case.v1.json` | §12.1 |
| `schemas/auto_checks.v1.json` | §9.4 |

### Config

| File | Content |
|---|---|
| `config/credit-agent/reward_weights.yaml` | §17 default weights |
| `config/credit-agent/routing_thresholds.yaml` | §9.5 |
| `config/credit-agent/rubric.yaml` | §7 dimension definitions |

### Tests

| Test suite | Covers |
|---|---|
| `tests/test_schema_validation.py` | Output schema |
| `tests/test_grounding_checks.py` | Quote overlap, ref resolution |
| `tests/test_reward_function.py` | §8 reference implementation |
| `tests/test_rubric_scoring.py` | §7 subscores |
| `tests/test_golden_regression.py` | CI gate |

### Documentation

| File | Content |
|---|---|
| `docs/credit-agent-eval-rl-spec.md` | This spec (source of truth) |
| `docs/credit-agent-runbook.md` | Operational runbook (create during build) |

---

## 17. Appendix: reference weights and thresholds

### 17.1 `config/credit-agent/reward_weights.yaml`

```yaml
reward_weights:
  w_dec: 0.30
  w_rat: 0.25
  w_grd: 0.25
  w_ext: 0.10
  w_proc: 0.10
  w_cost: 0.05
  w_lat: 0.03
  w_hall: 0.15

baselines:
  cost_usd: 1.00
  latency_seconds: 120

escalation_bonus:
  correct_escalation: 0.10
  caught_missing_docs: 0.05
  max_total_bonus: 0.10
```

### 17.2 `config/credit-agent/routing_thresholds.yaml`

```yaml
routing:
  hallucination_rate_max: 0.10
  support_rate_min: 0.80
  evidence_coverage_min: 0.75
  ingestion_score_min: 0.70
  high_confidence_approve_threshold: 0.80
  human_sample_rate:
    bootstrap: 1.00
    steady_state_approve: 0.20
    steady_state_escalate: 0.50
    steady_state_reject: 0.20
```

### 17.3 `config/credit-agent/rubric.yaml`

```yaml
rubric:
  dimensions:
  rationale:
    completeness:
      weight: 0.25
      scale: 0-4
    faithfulness:
      weight: 0.25
      scale: 0-4
    actionability:
      weight: 0.25
      scale: 0-4
    specificity:
      weight: 0.25
      scale: 0-4
  composite_weights:
    s_dec: 0.30
    s_rat: 0.25
    s_grd: 0.25
    s_ext: 0.10
    s_proc: 0.10
  acceptable_alternative_pairs:
    - [escalate, insufficient_information]
    - [insufficient_information, escalate]
```

### 17.4 Decision class confusion matrix template

Log monthly for drift detection:

|  | Human: approve | Human: reject | Human: escalate | Human: insufficient |
|---|---|---|---|---|
| **Agent: approve** | TP | FN dangerous | — | — |
| **Agent: reject** | FN missed | TP | — | — |
| **Agent: escalate** | — | — | TP | TP soft |
| **Agent: insufficient** | — | — | TP soft | TP |

Highlight **FN dangerous** (agent approves, human rejects) — alert immediately.

---

## Document history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-06-12 | Initial spec: evaluation, rubric, reward, templates, training pipelines |

---

*End of spec. Builder agent should treat this document as the authoritative requirements source.*
