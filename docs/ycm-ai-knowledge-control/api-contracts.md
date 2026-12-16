# API contracts (proposed)

All routes are authenticated with the existing YCM session unless explicitly marked public. All authorization must run server-side. Responses use `{ success: boolean, ... }` and stable error codes.

## Knowledge

### GET `/api/crm/knowledge`
Query: `q`, `category`, `serviceCode`, `language`, `status`, `tag`, `stateCode`, `department`, `page`, `limit`.

- Employees receive published items only.
- Managers receive published items plus review items within assigned scope.
- Admin/CEO may request drafts and archived items if permitted.
- Never trust a client-supplied role or scope.

### POST `/api/crm/knowledge`
Creates a draft only. Required: `title`, `category`, `contentType`, `body` or `assetUrl`, `languageCode`. Optional: `description`, `tags`, `serviceCodes`, `department`, `geography`, `visibility`, `sourceUrl`, `sourceName`, `lastVerifiedAt`, `nextReviewAt`.

### PATCH `/api/crm/knowledge/:id`
Edits a draft owned by the actor or content within explicit management scope. Published versions are immutable; editing creates a new draft version.

### POST `/api/crm/knowledge/:id/submit`
Submits the current draft for review.

### POST `/api/crm/knowledge/:id/review`
Body: `decision: approve | changes_requested | reject`, `note`. Reviewer must have scope and review permission.

### POST `/api/crm/knowledge/:id/publish`
Publishes an approved version. Requires explicit publish permission. Writes audit event and immutable version snapshot.

### GET `/api/crm/knowledge/:id/versions`
Returns versions visible to actor.

### POST `/api/crm/knowledge/:id/archive`
Archives the item; requires admin/CEO or explicit content-admin permission.

## AI

### POST `/api/crm/ai/knowledge`
Request:
```json
{
  "question": "राजस्थान में Farmer ID की प्रक्रिया क्या है?",
  "language": "hi",
  "serviceCode": "optional-service-code"
}
```

Response:
```json
{
  "success": true,
  "answer": "उत्तर केवल अधिकृत प्रकाशित सामग्री के आधार पर...",
  "citations": [
    {
      "itemId": "123",
      "title": "Farmer ID SOP",
      "version": 2,
      "lastVerifiedAt": "2026-12-01",
      "sourceUrl": "https://official.example.gov"
    }
  ],
  "confidence": "grounded",
  "needsReview": false
}
```

Rules:
- Do not return a citation not present in the authorized retrieval result.
- If no grounded result exists, return `confidence: "insufficient_sources"`, `needsReview: true`, and no fabricated answer.
- Rate-limit by user and role.
- Provider timeout/failure returns a safe error; never silently invent an answer.
- No direct browser-to-LLM calls.

## Academy

- GET `/api/crm/academy/courses`
- POST `/api/crm/academy/courses` (manager/admin draft creation)
- GET `/api/crm/academy/courses/:id`
- POST `/api/crm/academy/courses/:id/enroll`
- GET `/api/crm/academy/courses/:id/quiz`
- POST `/api/crm/academy/courses/:id/attempts`
- GET `/api/crm/academy/progress`

Quiz scoring is server-side. Never accept a client-supplied score or completion state.

## Admin and analytics

- GET `/api/crm/knowledge/admin/settings`
- PATCH `/api/crm/knowledge/admin/settings`
- GET `/api/crm/knowledge/admin/review-queue`
- GET `/api/crm/knowledge/admin/analytics`
- GET `/api/crm/ai/usage`

Settings are allowlisted (AI enabled, allowed model/provider key name, role limits, daily usage limits). Secrets themselves are configured in deployment secret storage and must never be returned by an API.

## Common error codes

`AUTHENTICATION_REQUIRED`, `FORBIDDEN`, `SCOPE_DENIED`, `VALIDATION_ERROR`, `NOT_FOUND`, `INVALID_STATE_TRANSITION`, `APPROVAL_REQUIRED`, `RATE_LIMITED`, `AI_NOT_CONFIGURED`, `AI_PROVIDER_UNAVAILABLE`, `INSUFFICIENT_APPROVED_SOURCES`, `DATABASE_NOT_CONFIGURED`.
