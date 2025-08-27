# FAQ — Workflow Semantics
<a id="top"></a>

**Purpose:** Explain when and how workflows trigger and how they compose with reusable actions.

**When to use:**  
- You need to know what runs on PR, push to main, tags, or nightly.
- You are calling a reusable workflow from another repo.
- You want to add a new step without breaking consumers.

---

## Seed questions
- What problem does this solve and when should I use it?
- How does this integrate with the rest of the pipeline?
- What are the inputs/outputs and common failure modes?
- How do I enable/disable it locally without diverging from CI?
- What best practices prevent flakiness or false greens?
- What logs or artifacts should I check first when it fails?


> **Contribute:** Propose Q&A via the **Contribution Proposal** issue form in the main repository.

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

---
_Last updated: 2025-08-27 09:28 UTC_

[↑ Back to top](#top)
