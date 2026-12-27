# RECKON: Role-Aware AI Orchestration

## Overview

This repository implements a **role-aware generative AI orchestration framework** built on hierarchical constraint enforcement and stateful execution. It is framed as a design pattern for operational workflows where different users need different permissions, context, outputs, and review boundaries.

> **Status:** Architectural prototype. The orchestration graph and node structure are implemented;
> nodes currently demonstrate routing and state transitions rather than live model calls. This repo
> is a design-pattern reference, not a deployed system.

Rather than exposing an open conversational interface, the system embeds generative models inside a governed workflow designed to:

- Preserve human cognitive effort  
- Enforce explicit role separation  
- Produce structured, auditable outputs  
- Enable deterministic execution paths  

The architecture is demonstrated through the Tag-Along Reader literacy implementation, but is intentionally designed to generalize across multi-role, governance-sensitive, and regulated environments where unclear handoffs or over-broad AI access can create risk.

---

## Core Design Principle

**AI should operate inside a workflow, not replace one.**

Most generative AI systems prioritize conversational flexibility.  
This framework prioritizes:

- Governance over novelty  
- Predictability over improvisation  
- Role clarity over universal access  
- Structured outputs over conversational drift  
- Earned autonomy over blanket automation  

The objective is controlled cognitive support, not answer substitution.

**Let machines work at machine speed. Keep people in charge of judgment.** Agents act on their own only for clear cases that fall inside a written Decision Contract. Anything outside the contract's boundary goes to the person with authority. Autonomy widens only as the agent proves itself against real cases.

Operationally, the pattern supports teams that need structured intake, role-specific routing, escalation boundaries, and auditable outputs instead of an open-ended chat surface.

---

## Decision Contracts as the Input

Every decision the system touches starts as a **Decision Contract**, agreed with the people who own the decision before any code depends on it. Each contract answers five questions, and each maps to part of this architecture:

| Contract part | Question | Where it lives in the architecture |
| --- | --- | --- |
| Evidence | What must be known before deciding, and from which source? | Request Intake and Context Grounding |
| Rule | How does the evidence lead to the decision? | Role-specific processing |
| Boundary | Where does the rule stop, and when must a person step in? | Constraint layer and escalation (Keep It Safe) |
| Authority | Who can make, approve or override the decision? | Role Router and review boundaries |
| Action | What happens next, and how is it recorded? | Structured output and Next Best Action |

When evidence is missing, stale or conflicting, the system keeps that uncertainty visible and hands the case to a person instead of guessing.

A free, browser-only [Decision Contract Builder](https://pathwayillumination.com/tools/decision-contract-builder/) shows the format.

---

## Architectural Model

The system operates as a **stateful execution graph**, not a free-form chat interface.

### System Flow

```mermaid
flowchart TD
    A[User Input] --> B[Request Intake]
    B --> C[Role Router]
    C --> D[Constraint Layer]

    D --> D1[Safety Constraints]
    D --> D2[Knowledge Alignment]
    D --> D3[Engagement Rules]

    D1 --> E[Role-Specific Processing]
    D2 --> E
    D3 --> E

    E --> F[Structured Output]
```

Each node reads from and writes to a shared state object.

The system transitions state, not conversation.

---

## Constraint Hierarchy

Constraints are enforced hierarchically:

1. **Safety Constraints**
   Override all downstream behavior.

2. **Knowledge Alignment Constraints**
   Restrict outputs to domain-grounded scaffolds.

3. **Engagement Constraints**
   Guide interaction without replacing human reasoning.

This layered model prevents drift, hallucinated authority, and role overreach.

---

## State Model (Conceptual)

The orchestration layer operates over structured state rather than isolated prompt calls.

Example state structure:

```
role
input_content
context
constraints_applied
ai_response
safety_flag
confidence_score
```

State persistence enables:

* Deterministic execution
* Auditability
* Role-aware routing
* Predictable downstream behavior

---

## RECKON Framework Alignment

This architecture aligns with the RECKON model:

* **R: Request Intake**
  Structured multi-turn input handling.

* **E: Extract & Structure**
  Validated JSON outputs and state updates.

* **C: Context Grounding**
  Domain-aware scaffolding and retrieval integration (RAG-ready).

* **K: Keep It Safe**
  Ambiguity detection, refusal logic, and critique layers.

* **O: Orchestrate Tools & Agents**
  Role routing and modular execution nodes.

* **N: Next Best Action**
  Structured scaffolds and guided follow-up outputs.

---

## Demonstration Use Case

The architecture is demonstrated through a literacy reflection system that includes:

* Student reflection workflows
* Teacher-controlled prompt injection
* Parent visibility boundaries
* Evidence-based response enforcement
* No always-on chatbot exposure

The implementation illustrates how role-aware orchestration preserves cognitive integrity while still leveraging generative AI capabilities.

---

## Operations Example: Clearing a New Hire to Work Independently

The same pattern applies to everyday business decisions. A team decides when a new hire can work without supervision:

* **Request Intake:** a team lead asks whether a new hire is ready.
* **Extract & Structure:** training records, shadowing sessions and quality reviews become structured evidence.
* **Context Grounding:** the role's requirements define what "ready" means.
* **Keep It Safe:** sensitive roles, a recent failed review, or a new hire asking for more time go to the manager.
* **Orchestrate Tools & Agents:** the agent checks each source and applies the rule only when every piece of evidence is present and current.
* **Next Best Action:** update access, notify the new hire and team, and record the decision.

Clear cases move at machine speed. Judgment calls stay with the manager.

---

## Design Principles

* AI is embedded infrastructure, not interface.
* Roles define capability boundaries.
* Constraints are explicit and hierarchical.
* Structured outputs replace conversational drift.
* Human oversight remains authoritative.
* Autonomy is earned: agents take on more only as they prove themselves on real cases.
* Decision Contracts come before code.

---

## Future Applications

This architectural pattern generalizes to:

* Compliance review systems
* Contract interpretation workflows
* Regulated document analysis
* Multi-role enterprise AI copilots
* Decision-support systems with audit requirements

---

## Architecture Documentation

Detailed architectural components are documented in the `/docs` directory:

- [System Overview](docs/01-system-overview.md)  
- [Constraint Hierarchy](docs/02-constraint-hierarchy.md)  
- [State Model](docs/03-state-model.md)  
- [Implementation Notes](docs/04-implementation-notes.md)  
- [Design Principles](docs/05-design-principles.md)  

These documents formalize the governance, orchestration, and state-driven design model underlying the framework.

---

## Tested in Practice

The same principles were tested in [Before the Quote](https://github.com/Tondie-HSPI/-before-the-quote-capstone), a graduate capstone that compared AI-guided follow-up questions with a fixed checklist over eight rounds of testing on synthetic businesses. The main lesson: AI cannot follow a rule nobody wrote down.

---

## Repository Purpose

This repository serves as an architectural showcase of role-aware generative AI system design.

---

## Acknowledgment

The literacy use case (Tag-Along Reader) that this architecture is demonstrated through was shaped
in collaboration with Crystal Winter, who served as subject-matter expert on the literacy/education
domain. Architecture design and implementation are my own.
