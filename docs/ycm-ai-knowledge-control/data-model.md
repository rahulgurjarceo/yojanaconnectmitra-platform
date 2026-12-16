# Data model and migration plan

## Existing tables to reuse

PR #16 introduces:
- `ycm_crm_library_items`
- `ycm_crm_team_members`
- `ycm_crm_agent_daily_metrics`

The current library table is a useful foundation, but it does not yet provide immutable versions, review decisions, service mappings, source verification, department ACLs or AI usage records.

The canonical Service Master already exists. Link knowledge to service codes; do not copy service names/pricing into a second catalogue.

## Proposed additive tables

Final SQL must be reviewed against the current schema before implementation.

### `ycm_crm_knowledge_versions`
- id, item_id, version_number
- title, description, body, asset_url, content_type
- source_name, source_url, source_published_at
- last_verified_at, next_review_at
- created_by, created_at
- unique(item_id, version_number)

### `ycm_crm_knowledge_reviews`
- id, item_id, version_id
- submitted_by, reviewer_user_id
- decision, note, decided_at

### `ycm_crm_knowledge_service_map`
- item_id, service_code
- unique(item_id, service_code)
- service_code references the canonical service master key after exact key type is confirmed.

### `ycm_crm_knowledge_audit`
- id, actor_user_id, action, item_id, version_id
- metadata JSONB allowlisted (no secrets/customer PII)
- created_at

### `ycm_crm_knowledge_acl`
- item_id, role, department_code, state_code, district_code, block_code, village_code
- explicit allow rules; define deny-by-default semantics and test them.

### `ycm_crm_academy_courses`
- id, title, description, department_code, status, visibility, created_by, created_at, updated_at

### `ycm_crm_academy_lessons`
- id, course_id, title, content_type, content_ref, sort_order

### `ycm_crm_academy_quizzes` and `ycm_crm_academy_questions`
- question content and answer key stay server-side.

### `ycm_crm_academy_attempts`
- user_id, quiz_id, answers JSONB, score, passed, submitted_at
- server calculates score.

### `ycm_crm_ai_usage`
- actor_user_id, role, provider, model, request_id
- input_tokens, output_tokens, latency_ms, estimated_cost_minor
- citation_item_ids, outcome, created_at
- avoid storing full prompt/answer by default; define short retention for diagnostic text if enabled.

### `ycm_crm_knowledge_settings`
- key, value JSONB, updated_by, updated_at
- allowlisted settings only; no provider secrets.

## Migration sequencing warning

Do not create or run a migration numbered 063 on top of the current repository. The open PRs #12, #14 and #16 have competing uses of migration 063; PR #12 also mentions 064. The migration README in the Library branch currently ends at 062.

Before writing a production migration:
1. Review and reconcile all open PR migration numbers and contents.
2. Establish one canonical ordered migration chain.
3. Assign the next unused number only after reconciliation.
4. Run migration tests against an isolated PostgreSQL database.
5. Apply to staging only after backup and explicit approval.
6. Verify rollback/restore plan; migrations should be additive and idempotent where appropriate.

No production migration is performed by this developer package.
