# Red Team Protocol

The reference for how the `red-team` extension works and why. The README covers installing and running it; this page covers the rules behind it.

## Contents

1. [Overview](#1-overview)
2. [Where it runs](#2-where-it-runs)
3. [Trigger criteria](#3-trigger-criteria)
4. [Lens catalog](#4-lens-catalog)
5. [Settling the findings](#5-settling-the-findings)
6. [Failure cases](#6-failure-cases)
7. [No rewriting historical records](#7-no-rewriting-historical-records)
8. [Optional: drift review in the implementing repository](#8-optional-drift-review-in-the-implementing-repository)
9. [Optional: periodic audit](#9-optional-periodic-audit)

## 1. Overview

Correctness (`/speckit.clarify`) and consistency (`/speckit.analyze`) checks cannot surface certain classes of issue: prompt injection through untrusted LLM inputs, self-approval gaps in workflows that are internally consistent, race conditions when configuration changes, drift between two halves of an interface contract, and "immutable" records that nothing actually protects. The red team adds an adversarial layer.

```mermaid
flowchart TD
    subgraph clarify ["/speckit.clarify"]
        A("correctness")
    end
    subgraph redteam ["/speckit.red-team.run"]
        B("adversarial — THIS protocol")
    end
    subgraph plan ["/speckit.plan"]
        C("architecture (now hardened)")
    end
    subgraph analyze ["/speckit.analyze"]
        D("consistency — cross-artifact")
    end
    A --> B
    B --> C
    C --> D
```

**Inputs**: a functional spec, either a Spec Kit working record (`specs/<feature-id>/spec.md`) or a graduated spec in your own docs tree, plus the project's lens catalog at `.specify/extensions/red-team/red-team-config.yml`.

**Output**: a findings report at `specs/<feature-id>/red-team-findings-<YYYY-MM-DD>[-NN].md` with a resolution recorded for every finding. After the session closes, only the Test column of its failure cases is still filled in. A project that archives finished features can move the report to `99_Archive/red-team/<feature-id>/`; the gate looks there too.

## 2. Where it runs

After `/speckit.clarify` and before `/speckit.plan`: the spec is clarified, then attacked, and only then is the architecture settled.

```mermaid
flowchart LR
    S("/speckit.specify")
    C("/speckit.clarify")
    R("/speckit.red-team.run<br>(qualifying specs)")
    P("/speckit.plan")
    T("/speckit.tasks")
    A("/speckit.analyze")
    I("/speckit.implement")
    S --> C --> R --> P --> T --> A --> I
```

A spec that matches one or more trigger criteria must have a findings report before `/speckit.plan`. The mandatory `before_plan` gate (`/speckit.red-team.gate`) enforces this. The commands call the rule "Principle VIII"; if your project's constitution adopts it under another number, the gate works the same. Other specs may be red-teamed voluntarily.

## 3. Trigger criteria

A spec qualifies if it touches any one of these six categories:

| # | Category | Trigger condition |
|---|---|---|
| 1 | `money_path` | Computes, transfers, or represents monetary values (fees, amounts, rates, allocations). |
| 2 | `regulatory_path` | Is subject to regulatory requirements (identity checks, privacy law, audit reporting). |
| 3 | `ai_llm` | Relies on LLM inference for a correctness-sensitive output (classification, summarisation, scoring, extraction). |
| 4 | `immutability_audit` | Declares immutability or audit-trail guarantees. |
| 5 | `multi_party` | Coordinates two or more human roles with different authority (approvals, sign-offs, overrides). |
| 6 | `contracts` | Defines an upstream or downstream interface contract (API boundary, document handoff, data format). |

The gate and the run command use the same keyword table, listed in both command files. A project can also declare its criteria in its constitution under `## Red Team Trigger Criteria`.

## 4. Lens catalog

A lens is a named adversarial perspective with its own attack questions (`core_questions`), the triggers it applies to (`trigger_match`), a severity weight and a limit on findings. The shipped `config-template.yml` has four lenses that cover all six categories between them. A fuller catalog might look like this:

| Lens | Adversarial angle | Triggers |
|---|---|---|
| Regulatory Adversary | Examiner's perspective: what gets flagged in enforcement? | `regulatory_path`, `money_path` |
| AI/LLM Adversary | Hallucination, prompt injection, silent failure, randomness | `ai_llm` |
| Immutability Adversary | Mutation paths, retroactive edits, silent overwrites | `immutability_audit` |
| Money-Math Adversary | Precision, rounding, currency, negative numbers | `money_path` |
| Race/Concurrency Adversary | Race conditions, double submits, reordering | `multi_party`, `contracts` |
| Trust-Boundary Adversary | Implicitly trusted inputs, authorisation gaps, privilege escalation | `multi_party`, `contracts` |
| Configuration-Drift Adversary | Settings changed mid-process, stale snapshots | `immutability_audit`, `contracts` |
| Human-Error Adversary | Misclicks, misreadings, fatigue | `multi_party`, `ai_llm` |
| Documentation-Drift Adversary | Terms that differ between specs, stale references | `contracts`, `regulatory_path` |

### Lens selection

The command selects three to five lenses whose `trigger_match` overlaps the spec's matched triggers. When more than five match, it ranks them by overlap, then `severity_weight`, then name, and proposes the top five. `--yes` accepts the proposal; otherwise the maintainer can accept, swap or expand it.

### Who attacks

The lenses run as separate agents, in parallel. The agent that wrote or edited the spec does not attack it. The report's `Attacked by` line says whether separate agents or the author did the attacking, and the gate repeats it.

## 5. Settling the findings

Findings are sorted into two lists rather than walked through one by one:

- **Technical findings** have a right answer, and the product behaves as the spec already intends once it is applied. They are confirmed together, as one list.
- **Owner decisions** are choices only the person responsible for the product can make: who may see or do something, money, what leaves the organisation, legal duties, accepting a CRITICAL or HIGH risk, or what the feature does for its users. They are asked as one short list, each with options and a recommendation.

Anything unclear is an owner decision. A recommendation is never recorded as an answer.

Every finding then gets exactly one category:

```mermaid
flowchart TD
    F("Finding")
    SF("spec-fix")
    OQ("new-OQ")
    AR("accepted-risk")
    OS("out-of-scope")
    F --> SF
    F --> OQ
    F --> AR
    F --> OS
    SF --> SFE("Correct the live spec")
    OQ --> OQE("Add to the spec's Open Questions<br>with a named owner")
    AR --> ARE("Add to the spec's Accepted Risks<br>with the reason")
    OS --> OSE("Point to the spec that owns it;<br>no edit here")
```

Accepted risks that touch a regulatory duty are tagged `[regulatory-review]`. Who must confirm those, and by when, is for your project's constitution to say.

## 6. Failure cases

Every CRITICAL and HIGH finding lists the concrete ways it can happen, at most five, each as *when* (the exact situation) and *must* (the one right result). They add no step of their own:

- The gate has `/speckit.plan` copy the cases into `plan.md`, and `/speckit.tasks` turns each one into a test task.
- Whoever reviews the finished code records the test that proves each case.
- A case with no test and no reason is a review finding.

## 7. No rewriting historical records

**Resolution edits land in live documents only.**

| Path pattern | Category | Editable during resolution? |
|---|---|---|
| Your graduated docs tree (for example `04_Functional_Specs/*`, `03_Product_Requirements/PRD_*`, `02_System_Architecture/*`, `01_Business_Overview/*`) | Live document | ✅ Yes |
| `.specify/memory/constitution.md` | Live governance | ✅ Yes |
| `.specify/templates/*` | Live tooling config | ✅ Yes |
| `specs/<feature-id>/spec.md`, `plan.md`, `tasks.md`, `research.md`, `data-model.md`, `contracts/*`, `quickstart.md`, `checklists/*` | Spec Kit working record | ❌ No, unless listed in `editable_paths` |
| `specs/<feature-id>/red-team-findings-*.md` | This extension's own report | ✅ Yes |
| `99_Archive/*` | Archive | ❌ Never |

Working records in `specs/<feature-id>/` show what was decided at a point in time. Rewriting them destroys that trail.

Some projects have no graduated docs tree and keep `specs/<feature-id>/spec.md` as the live spec. They can list it under `editable_paths` in the lens catalog, for example `editable_paths: ["specs/*/spec.md"]`. The default is an empty list.

If a finding's natural fix would mean editing a protected file, use (a) the live equivalent, (b) an accepted risk on a live spec, or (c) an out-of-scope reference to a future feature.

## 8. Optional: drift review in the implementing repository

This section and the next are suggestions. The extension does not enforce them.

When specs live in one repository and the code in another, the code can drift from the spec after the red team. A project can ask that:

- a pull request implementing a spec has a short "Drift Red Team" section saying where the code differs from the spec;
- drift findings use the same four categories as spec findings, so there is one way to settle them.

## 9. Optional: periodic audit

A project can also compare the finished code with its specs on a schedule. One workable rhythm:

```mermaid
flowchart TD
    A("Regular baseline<br>for example quarterly")
    B("After an event<br>regulatory change, incident,<br>major spec change")
    C("When drift builds up<br>several HIGH findings<br>since the last audit")
    E("Audit record")
    A --> E
    B --> E
    C --> E
```

Choose the interval and thresholds that suit the project.
