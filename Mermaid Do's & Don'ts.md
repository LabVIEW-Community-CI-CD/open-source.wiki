# Mermaid Do's & Don'ts
<a id="top"></a>
**Summary:** Guidance for writing GitHub-safe Mermaid diagrams so they always render correctly in this wiki.

## Do
- Use `graph TD;` (top-to-bottom) or `graph LR;` explicitly.
- **Quote labels** that contain punctuation, slashes, parentheses, or hyphens: `A["Build PPL x64"]`.
- End flow lines and node definitions with **semicolons**.
- Keep labels **ASCII-only** (no emoji or smart quotes).
- Use `sequenceDiagram` for step-by-step flows; keep labels simple.

## Don't
- **Do not** put HTML inside labels (e.g., `<br/>`), it will fail GitHub's renderer.
- Avoid unquoted labels with characters like `(`, `)`, `/`, `-`, `,`.
- Avoid non-ASCII punctuation such as `—` (em-dash) or `→` arrows in labels.

## Minimal Templates

Top-down flow:
```mermaid
graph TD;
A["Repo Event: PR / Push / Tag"] --> B["Reusable Workflow"];
B --> C["Dispatcher (PowerShell)"];
C --> D["Integrity Gate: Dev Mode ON + MIP"];
D --> E["Unit Tests"];
E --> F64["Build PPL x64"];
E --> F32["Build PPL x86"];
F64 --> G["Package VIP: Merge x86 and x64"];
F32 --> G;
G --> H["Draft Release and Assets"];
```

Sequence:
```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```

**See also:** [[Figures & Architecture Diagrams]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)
