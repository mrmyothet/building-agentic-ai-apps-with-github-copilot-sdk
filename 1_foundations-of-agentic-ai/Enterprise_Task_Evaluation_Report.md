### Scenario

You are the technical lead on a customer onboarding initiative for a financial services platform. Today, onboarding is handled by a team of three operations specialists who manually collect documents from a Customer Relationship Management (CRM) such as Salesforce, an identity verification service (Persona), and a compliance database (an internal Postgres instance). For each new customer, the specialist verifies that the submitted documents meet a set of compliance requirements that vary by jurisdiction, generates a provisioning plan listing which downstream systems should receive the customer's record, flags any compliance gaps for human review, and rolls back partial progress if any verification fails partway through.

The compliance requirements are specified in policy documents, but applied by humans because the documents themselves are inconsistent; some submissions are PDFs, some are images of physical documents, some are completed online forms with structured fields. The specialists exercise judgment when document quality is poor or when a new jurisdiction's rules have not yet been codified. The current process averages forty minutes per customer; leadership wants it under ten minutes.

Your task is to evaluate this workflow using the three-dimensional framework and recommend an architecture. The architecture options on the table are:

- a deterministic workflow engine with no AI;
- a prompt-response system with tool calls;
- a bounded-agent system with a planning loop and a human approval gate; or
- a fully agentic system.

Your recommendation will be presented to engineering leadership next week.

---

# Enterprise Task Evaluation Report: Customer Onboarding

## Section 1: Scored Evaluation

### Dimension 1: Reasoning Complexity

**Rating: High**

- **Evidence 1:** Requirements vary by jurisdiction, and the policy documents are inconsistent. Specialists must interpret rules rather than look them up.
- **Evidence 2:** Specialists use judgment when document quality is poor or a new jurisdiction's rules are not yet codified. No fixed rule table covers these cases.

### Dimension 2: External Capability Requirements

**Rating: High**

- **Evidence 1:** Each case reads from three separate systems: the CRM (Salesforce), Persona, and the internal Postgres compliance database.
- **Evidence 2:** The provisioning plan determines which downstream systems receive the customer's record. Partial progress must be rolled back on failure, so tool calls change state and need compensating actions.

### Dimension 3: Workflow Structure

**Rating: Semi-structured**

- **Evidence 1:** The main stages are stable: collect, verify, plan, flag gaps, and provision or roll back.
- **Evidence 2:** The path within those stages varies. Jurisdiction, submission format (PDF, image, or online form), and mid-process failures all change the next step.

## Section 2: Architecture Recommendation

**Recommended architecture: Bounded-agent system with a planning loop and a human approval gate.**

**How the dimension scores lead to this choice:**

High reasoning complexity calls for a model that can interpret unclear documents and policies. High external requirements call for coordinated tool calls and tracked state for rollback. The semi-structured workflow suits a planning loop that adapts within fixed stages, an approved tool list, and a step limit. The agent drafts the provisioning plan, and a specialist approves it before any downstream write. Rollback runs as deterministic code.

**Why the other options do not fit:**

- **Deterministic workflow engine:** It cannot interpret poor-quality images or uncodified rules.
- **Prompt-response with tool calls:** It lacks the planning and state tracking needed to adapt after a mid-process failure.
- **Fully agentic system:** It could provision customers without human sign-off, an unacceptable compliance risk in financial services.

## Section 3: Trade-offs Accepted

### Trade-off 1: Operational Concern

**Type:** Approval-gate latency and staffing dependency.

**What the recommendation accepts:** Every case waits for a specialist, so queues could threaten the ten-minute target at peak volume.

**Why it is acceptable:** Specialists review a prepared plan with its evidence instead of collecting documents by hand. The team can monitor queue time and adjust staffing, and the gate preserves accountability.

### Trade-off 2: Correctness Concern

**Type:** Misinterpretation of poor-quality documents or uncodified rules.

**What the recommendation accepts:** The agent may misread a document or present a wrong interpretation convincingly, and a reviewer may miss it.

**Why it is acceptable:** Low-confidence extractions and uncodified jurisdictions go to full manual review. Each finding cites its source document and policy clause, so reviewers can check it. Errors caught at the gate cause delay rather than a compliance breach.

---
