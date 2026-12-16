# Implementation and QA checklist

## Workstream A — finish existing Library foundation

- [ ] Review PR #16 and resolve all review feedback.
- [ ] Fix role/visibility behavior using one shared authorization helper.
- [ ] Add update, submit, approve, reject, publish and archive actions.
- [ ] Add immutable version snapshots.
- [ ] Add source name, official source URL, verification date and review due date.
- [ ] Add department and geography access scopes.
- [ ] Add mapping to canonical service codes.
- [ ] Add secure file storage and signed upload/download if file uploads are introduced.
- [ ] Add search filters and pagination.
- [ ] Add audit events for all mutations.

## Workstream B — AI Knowledge Assistant

- [ ] Provider-neutral server adapter.
- [ ] Server-only API credentials.
- [ ] Retrieval from published, authorized items only.
- [ ] Full-text search first; vector search is a later optimization.
- [ ] Citation IDs and version validation.
- [ ] Safe insufficient-source response.
- [ ] Prompt-injection defense and output validation.
- [ ] Per-user/role rate limits.
- [ ] AI usage and estimated cost reporting.
- [ ] AI feature kill switch.
- [ ] No customer PII or customer document indexing.
- [ ] Tests proving one role cannot retrieve another role's content.

## Workstream C — Employee Academy

- [ ] Courses and lessons.
- [ ] Department/role assignment.
- [ ] Server-scored quizzes.
- [ ] Attempt limits and retake policy.
- [ ] Progress dashboard for employee and manager.
- [ ] Training completion audit event.

## Workstream D — Admin Control

- [ ] Role/department/geography permissions.
- [ ] Review queue.
- [ ] Content lifecycle controls.
- [ ] Version comparison and rollback by creating a new version (never mutate history).
- [ ] AI enable/disable and per-role limits.
- [ ] Search/usage analytics.
- [ ] Stale-content review reminders.

## Required tests

1. Anonymous request receives 401.
2. Employee cannot create, approve, publish, archive or edit another user's draft.
3. Employee cannot see draft or archived item.
4. Manager sees only assigned department/team/geography.
5. Admin/CEO permission checks are server-side.
6. Published item edit creates a new version; old version remains unchanged.
7. AI retrieval excludes drafts, archived and unauthorized documents.
8. AI citations are limited to retrieved item/version IDs.
9. AI returns insufficient-source state when no approved source exists.
10. Prompt injection in a document cannot change system behavior or expose secrets.
11. Customer PII never enters the knowledge index or AI usage log.
12. Quiz score is calculated server-side.
13. All content and settings mutations produce audit events.
14. Rate limits and provider failure behavior are tested.
15. Existing CRM routes and service-master tests continue to pass.

## Release gates

- [ ] Reconcile migration numbering collisions across open PRs.
- [ ] Run unit/contract tests.
- [ ] Run `npm run lint`.
- [ ] Run `npm run build`.
- [ ] Run security and dependency audits.
- [ ] Review desktop and mobile layouts.
- [ ] Test with CEO, manager, team lead and employee test accounts.
- [ ] Apply migrations to staging only after backup.
- [ ] Complete staging smoke test and restore rehearsal.
- [ ] CEO explicitly approves production release.

## MVP acceptance criteria

A new employee can sign in to the existing CRM, search approved SOPs, open a service guide, ask the AI a question and receive a grounded answer with citations. The employee cannot view internal-only content or change official content. An authorized manager can submit/review content within scope. An authorized Admin/CEO can approve and publish it, view version history and audit logs, and disable AI. No production deployment or database migration is implied by this checklist.
