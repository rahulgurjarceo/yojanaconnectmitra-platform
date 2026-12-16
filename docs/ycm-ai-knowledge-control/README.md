# YCM ONE — AI Knowledge & Control Center MVP

**Status:** Developer package / implementation blueprint  
**Integration target:** Existing YCM CRM in this repository  
**Base foundation:** `feat/ycm-crm-library-workforce` (PR #16)  
**Do not deploy from this branch until review, migration reconciliation, CI and staging validation are complete.**

## Product goal

Turn the existing CRM Knowledge Library into a governed, searchable, multilingual knowledge and training system. It must remain part of the existing YCM CRM, not a separate application.

## MVP scope

1. **Knowledge Library** — approved articles, SOPs, FAQs, links and metadata.
2. **Service Master links** — connect each knowledge item to one or more existing service codes/domains; do not duplicate the canonical service catalogue.
3. **Governance** — draft → review → approved → published; version history; archive; reviewer notes.
4. **Access control** — reuse the existing signed session and server-side role checks; enforce role, department and geography scope on the server.
5. **AI Knowledge Assistant** — retrieve only published, authorized knowledge; answer with item/source references; say when the approved knowledge base has no answer.
6. **Employee Academy (MVP-lite)** — learning modules, required courses, quiz attempts and progress.
7. **Admin Control** — manage categories, visibility, publication, retention, AI availability and usage limits.
8. **Audit & analytics** — immutable event trail for changes, approvals, AI requests and access-denied events; basic usage dashboard.

## Existing repository facts

- Application uses Next.js App Router, React and TypeScript.
- Database access uses PostgreSQL through `postgres`.
- Authentication uses the existing `sessionCookieName()` and `verifySession()` helpers in `lib/ycm-access-control`.
- Existing Library/Workforce foundation is in PR #16:
  - `app/api/crm/library/route.ts`
  - `app/api/crm/workforce/route.ts`
  - `app/crm-workspace/page.tsx`
  - `database/migrations/063_crm_library_workforce.sql`
- Existing canonical Service Master is `app/api/service-master/route.ts` and related service tables. Knowledge items should reference its `service_code` rather than create a competing service master.

## Non-negotiable governance

- AI-generated text is always a **draft** until an authorized reviewer approves it.
- AI answers must show the knowledge item title, version, last-verified date and source URL where available.
- AI must not invent government eligibility, benefit amounts, fees, processing times or guaranteed outcomes.
- If approved content is missing, stale or conflicting, the answer must say so and route the employee to review/escalation.
- Never index customer PII, Aadhaar/PAN numbers, bank details, OTPs, passwords, private case notes or uploaded customer documents into the general knowledge index.
- Customer AI, Employee AI and CEO/Admin AI use separate authorization scopes. No cross-role retrieval.
- No external web search or third-party action is performed by default. Any future external research connector must be allowlisted, logged and human-reviewed.
- Prices, commissions, employee permissions and company policies remain controlled data; AI may explain but cannot change them.
- Never automatically submit a government form, make a payment, or contact a customer from an AI answer.

## Delivery phases

### Phase 0 — safe foundation
Review PR #16; resolve migration numbering collisions before any database migration is run. Add tests for role visibility and approval transitions.

### Phase 1 — governed Knowledge Library
Add edit, submit-for-review, approve, reject, publish, archive, version history, filters, tags, service mapping and source/verification metadata.

### Phase 2 — AI Knowledge Assistant
Add provider-neutral server-side AI adapter, retrieval over published authorized content, citations, prompt-injection defenses, rate limits, token/cost logging and refusal/fallback behavior.

### Phase 3 — Employee Academy
Add learning modules, quiz banks, attempts, completion state and manager reporting. Keep certificates internal until certification policy is approved.

### Phase 4 — analytics and controlled research
Add stale-content alerts, review queues, usage metrics and optional official-source research workflow. Research output remains draft until approval.

## Definition of done

- Existing CRM login/session works; no second identity system.
- Employee cannot read draft, archived or out-of-scope content by changing a URL or API parameter.
- Employee cannot publish or approve content.
- Manager can review only assigned department/team scope.
- Admin/CEO actions are permission-checked on the server and audited.
- Every published item has owner, approver, source, version, language and review date.
- AI response citations resolve to authorized published items only.
- No AI provider secret is sent to the browser.
- Automated contract tests, lint, production build and security checks pass.
- Migration is applied only to staging after backup and explicit release approval.

## Related documents

- [Architecture](./architecture.md)
- [API contracts](./api-contracts.md)
- [Data model and migration plan](./data-model.md)
- [Implementation and test checklist](./implementation-checklist.md)
