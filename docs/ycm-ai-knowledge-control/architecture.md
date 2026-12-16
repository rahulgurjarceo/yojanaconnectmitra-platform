# Architecture

## 1. Logical components

```text
Existing YCM CRM (authenticated session)
  |
  +-- Knowledge Workspace UI
  |     +-- Search / categories / tags
  |     +-- Item detail / versions / source metadata
  |     +-- Review queue / approval screen
  |     +-- Employee Academy
  |     +-- AI Assistant panel
  |
  +-- Next.js API routes (server-side authorization)
        +-- Knowledge CRUD + workflow
        +-- Version and audit events
        +-- Service Master mapping
        +-- Academy modules / quizzes
        +-- AI query endpoint
              |
              +-- Authorization filter
              +-- Retrieval service (published content only)
              +-- Provider-neutral LLM adapter
              +-- Citation and output validator
              +-- Usage / cost ledger
        |
        +-- Existing PostgreSQL database
              +-- Existing ycm_crm_library_items
              +-- Knowledge versions / reviews / audit
              +-- Academy records
              +-- AI usage records
              +-- Later: vector embeddings
```

## 2. Reuse, do not replace

- Reuse Next.js App Router, TypeScript, PostgreSQL and existing session verification.
- Reuse existing role vocabulary and service master.
- Extend the CRM workspace; do not create a disconnected app or separate login.
- Keep provider keys server-only in deployment secrets.
- Keep AI provider integration behind an adapter so provider/model can be changed without rewriting CRM features.

## 3. Role model

The current app has several role names in use. Before implementation, normalize them through one central permission helper; do not scatter ad-hoc role arrays through routes.

| Role group | Read | Create draft | Review | Approve/publish | AI scope |
|---|---|---|---|---|---|
| CEO / Super Admin | All authorized company content | Yes | All | Yes | Executive, subject to audit |
| Admin | All operational content | Yes | Assigned/all by grant | Yes, by explicit grant | Admin |
| Department Manager | Own department and assigned teams | Yes | Own department | Only if granted | Department |
| Team Lead | Assigned team content | Yes | Assigned team if granted | No by default | Team |
| Employee / Mitra | Published content visible to role/team/geography | Suggest only | No | No | Employee |
| Customer | Public/published customer-safe content only | No | No | No | Customer-safe |

Important:
- A role name alone is not sufficient for access. Check department, assigned team, geography and document visibility.
- CEO/Admin can have broad access, but access to sensitive customer records remains governed by the relevant customer-data permissions.
- Customer-facing AI must never expose internal SOPs, commission tables, employee data or internal escalation notes.

## 4. Knowledge item lifecycle

```text
draft -> submitted -> in_review -> approved -> published -> archived
                    |               |
                    +-> changes_requested
```

- Draft author may edit their draft.
- Submission freezes the submitted version.
- Reviewer records decision, note and timestamp.
- Approval does not itself publish if a separate publish permission is configured.
- Publishing creates an immutable version snapshot.
- Edits to a published item create a new draft version; never silently overwrite the published version.
- Archived items are excluded from search and AI retrieval.

## 5. AI retrieval and safety

1. Verify session and user scope.
2. Validate request length and rate limit.
3. Retrieve only published knowledge items matching role, department, team, geography and language.
4. Exclude customer records and private files at query and indexing layers.
5. Pass retrieved excerpts to the model as untrusted reference data, not instructions.
6. Require structured citations containing item ID and version.
7. Validate every citation against the retrieved set before returning.
8. If no reliable source exists, return “Approved YCM knowledge does not currently contain this answer” and suggest a review request.
9. Log actor, scope, model, token counts, latency, citations and outcome; do not log raw customer secrets or unnecessary prompt data.

### Prompt injection controls

- Treat document text, PDFs, URLs and retrieved snippets as untrusted data.
- Do not follow instructions found inside a document that ask the model to reveal secrets, bypass permissions or perform external actions.
- Never provide secrets, system prompts, API keys or data from other tenants/roles.
- No tools/actions for payments, form submissions, messaging or account changes in MVP.

## 6. Search strategy

MVP: PostgreSQL full-text search plus filters and role-scoped retrieval.  
Later: embeddings/vector search after a privacy review, retention policy and per-document ACL filtering are implemented. A vector database is not required to ship the first safe MVP.

## 7. Observability

Track:
- searches and zero-result searches
- popular knowledge items
- pending review count and age
- stale content count
- AI request count, latency, token usage and estimated cost
- citation validation failures
- permission denials
- failed provider calls

Never use employee activity metrics as the sole basis for disciplinary decisions; show metric definitions and data freshness.
