# Data Model: Custom Health-Check Endpoint

## Persistent data

None. The health check is a static application-availability response and MUST NOT access a
database, file store, or external service.

## Response value

| Field | Type | Required | Constraints |
|---|---|---:|---|
| `status` | string | Yes | Exact value `UP`; no additional response properties |

## Relationships and lifecycle

No entities, relationships, identity rules, state transitions, or persistence lifecycle
apply. Each request independently returns the same contract while the application is
running.
