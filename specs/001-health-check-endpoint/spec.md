# Feature Specification: Custom Health-Check Endpoint

**Feature Branch**: `001-health-check-endpoint`

**Created**: 2026-12-05

**Status**: Draft

## Clarifications

### Session 2026-12-05

- Q: Should `GET /health` return exactly `{"status":"UP"}` with no additional JSON fields? -> A: Exact JSON object with only `status: "UP"`.

**Input**: User description: "Add a simple custom health-check endpoint so I can verify the application is running. GET /health. Returns HTTP 200 with JSON: {\"status\":\"UP\"}. No authentication required. I must be able to start the app and call it with curl, Postman, or HttpClient. Do not use Spring Boot Actuator; keep it a plain controller endpoint. An integration test using Rest Assured must call GET /health and assert HTTP 200 and body status 'UP'. The test must run under mvn verify."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Verify application availability (Priority: P1)

As a developer or operator, I want to request a health-check endpoint so that I can quickly verify that the application is running and accepting HTTP requests.

**Why this priority**: This provides the minimum operational signal needed to confirm application availability.

**Independent Test**: Start the application, send an unauthenticated GET request to `/health` using curl, Postman, or an HTTP client, and verify the response status and JSON body.

**Acceptance Scenarios**:

1. **Given** the application is running, **When** a client sends an unauthenticated GET request to `/health`, **Then** the application returns HTTP 200.
2. **Given** the application is running, **When** a client sends an unauthenticated GET request to `/health`, **Then** the response body is exactly the JSON object `{"status":"UP"}` with no additional properties.
3. **Given** the application is running, **When** a client requests `/health` using curl, Postman, or an HTTP client, **Then** the request succeeds without credentials.

---

### User Story 2 - Verify the health contract automatically (Priority: P2)

As a developer, I want an automated integration test for the health-check endpoint so that regressions are detected during the normal verification build.

**Why this priority**: Automated verification prevents a simple operational contract from silently breaking between changes.

**Independent Test**: Run the project's verification build and confirm that the health-check integration test executes and validates the successful response.

**Acceptance Scenarios**:

1. **Given** the application test environment is available, **When** the verification build runs, **Then** an integration test sends GET `/health` and asserts HTTP 200.
2. **Given** the integration test receives the health response, **When** its body is checked, **Then** it exactly matches the JSON object `{"status":"UP"}` with no additional properties.
3. **Given** the project build does not currently execute integration tests during its verification goal, **When** the feature is planned, **Then** the plan and tasks include the required build configuration change.

### Edge Cases

- The response MUST remain valid JSON and exactly match `{"status":"UP"}` with no additional properties.
- The endpoint MUST remain available without authentication, cookies, or session state.
- The endpoint MUST NOT depend on a database, external service, or Spring Boot Actuator.
- Requests using unsupported HTTP methods at `/health` MUST NOT return the successful GET response.
- The integration test MUST fail if the endpoint returns a non-200 status or does not exactly match `{"status":"UP"}`.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The application MUST expose a health-check operation at the exact path `/health`.
- **FR-002**: The health-check operation MUST accept GET requests.
- **FR-003**: A successful GET request to `/health` MUST return HTTP status 200.
- **FR-004**: A successful GET request to `/health` MUST return the exact JSON object `{"status":"UP"}` with no additional properties.
- **FR-005**: The health-check operation MUST be accessible without authentication, authorization, cookies, or session state.
- **FR-006**: The health-check response MUST be produced by the application itself and MUST NOT require Spring Boot Actuator, a database, or an external service.
- **FR-007**: Requests using unsupported HTTP methods at `/health` MUST NOT return the successful GET response.
- **FR-008**: The project MUST include an automated integration test that sends GET `/health`, asserts HTTP status 200, and verifies that the response body exactly matches `{"status":"UP"}` with no additional properties.
- **FR-009**: The integration test MUST execute as part of the Maven `verify` goal, including through `./mvnw verify` when the Maven wrapper is available.
- **FR-010**: If the existing Maven build does not execute integration tests during `verify`, the implementation plan and tasks MUST include adding the required Failsafe plugin or equivalent build configuration.
- **FR-011**: The integration test MUST use Rest Assured for HTTP assertions. WireMock MUST be used for external-service stubs only when an external service is introduced; this feature requires no external service.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In 100% of verification attempts while the application is running, an unauthenticated GET request to `/health` returns HTTP 200 and the exact JSON object `{"status":"UP"}`.
- **SC-002**: A developer can verify application availability using curl, Postman, or an HTTP client in under 30 seconds after the application has started.
- **SC-003**: The health-check verification requires zero credentials and zero external service availability.
- **SC-004**: The automated integration test passes during the project's verification build and fails when the endpoint does not return the exact `{"status":"UP"}` response.

## Assumptions

- The application has one locally reachable HTTP server with its existing configured base path and port.
- The feature does not introduce authentication, persistence, service dependencies, health aggregation, or detailed diagnostic information.
- The integration test can start or connect to the application in the project's established test environment.
- The existing Maven test workflow remains the canonical build workflow.
- WireMock is not required unless a future version of this feature adds an external service dependency.




