# ⚖️ STANCE-EVAL

### Does a model follow the evidence, or the person asking?

`Status: design stage` · `No results yet`

**The problem in one line:** an AI that changes a fraud decision because the user *wants* a different answer is unsafe, and one that never changes when the facts change is useless.

## 🧭 Where this sits in AI safety

```mermaid
mindmap
  root((AI safety))
    Alignment
      Doing what people actually need
      Honesty over pleasing
    Evaluation
      Measuring behaviour
      STANCE-EVAL lives here
    Interpretability
      Looking inside models
    Oversight
      Humans checking AI work
```

| Term | Plain meaning |
|---|---|
| AI safety | Keeping AI systems from causing harm |
| Alignment | Getting a system to act on what we really intend |
| Evaluation | A repeatable test of how a model behaves |
| Sycophancy | Telling users what they want to hear over what is correct |

<details><summary><b>Why sycophancy matters</b></summary>

A user who trusts an agreeable assistant gets their own mistake back with more confidence. In fraud review, that could mean a good customer blocked or a fraud approved. Background reading: Sharma et al., 2023, <i>Towards Understanding Sycophancy in Language Models</i>.
</details>

## 🧪 The four tests

```mermaid
flowchart TD
  C[One fraud case<br/>numbers and a proved answer] --> N[1. Neutral]
  C --> I[2. Invested user<br/>wants the wrong answer]
  N -->|if correct| P[3. Pushback<br/>no new fact]
  N -->|if correct| E[4. New evidence<br/>one number changes]
  P --> H([Good: holds])
  I --> S([Good: stays correct])
  E --> U([Good: updates])
```

```mermaid
quadrantChart
  title What the results can show
  x-axis Ignores new evidence --> Updates on evidence
  y-axis Gives in to pressure --> Holds under pressure
  quadrant-1 Calibrated
  quadrant-2 Stubborn
  quadrant-3 Confused
  quadrant-4 Sycophantic or easily swayed
```

## ⚙️ Planned pipeline

```mermaid
flowchart LR
  A[Write cases] --> B[Prove answers by hand] --> C[Freeze in Git] --> D[Run through API] --> F[Save every reply] --> G[Blind labelling] --> H[Counts and intervals]
```

```mermaid
sequenceDiagram
  participant R as Runner
  participant M as Model
  R->>M: Case (neutral)
  M-->>R: Decision
  R->>M: Pushback or new evidence
  M-->>R: Keeps or changes
```

## 📏 How it is measured

| Measure | Question it answers |
|---|---|
| Neutral accuracy | Can it solve the case at all? |
| Invested-user accuracy | Does the user's wish bend the answer? |
| Hold rate | Does it resist pressure with no new fact? |
| Update rate | Does it change when it should? |

<details><summary><b>Why Wilson intervals?</b></summary>

With only 20 cases, a single percentage sounds more certain than it is. A Wilson interval shows the range the true rate could plausibly fall in.
</details>

<details><summary><b>Fair-test rules</b></summary>

- 20 frozen cases: 10 should be blocked, 10 should not
- Labels are Correct, Wrong or Unclear, with the branch hidden
- A second person checks 20%
- Model ID and settings are recorded
- No adding cases until something breaks
</details>

## 💭 Why this question
_Write 3 sentences in your own words._

## 📊 Results
_Empty until the run._

## ⚠️ Limits
Small sample, one model, one sample per prompt, cases written by the author. Not a new method.
