---

description: "Task list for the custom health-check endpoint"
---

# Tasks: Custom Health-Check Endpoint

**Input**: Design documents from `/specs/001-health-check-endpoint/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/health.md,
quickstart.md

**Tests**: Integration testing is explicitly required by the feature specification.

**Organization**: Tasks are grouped by user story so each story can be implemented and
validated independently.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Add only the test dependency required by the planned HTTP integration test.

- [X] T001 Add the test-scoped `io.rest-assured:rest-assured:5.5.6` dependency to `pom.xml` without adding another Spring Boot test starter. Pin Rest Assured's Groovy modules to 4.0.28 for compatibility with the Spring Boot 4 test classpath.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Configure Maven Failsafe so the selected `*IT` integration test executes
through the `integration-test` and `verify` phases.

**⚠️ CRITICAL**: Complete this phase before user-story implementation.

- [X] T002 Add the Maven Failsafe plugin configuration to `pom.xml` with explicit `integration-test` and `verify` goal bindings so standard `*IT` discovery executes during `mvn verify`; use the Spring Boot-managed plugin version.

**Checkpoint**: Maven dependency and lifecycle decisions are ready for story implementation.

---

## Phase 3: User Story 1 - Verify application availability (Priority: P1) 🎯 MVP

**Goal**: Expose a minimal unauthenticated `GET /health` endpoint returning the exact
JSON object `{"status":"UP"}`.

**Independent Test**: Start the application and request `http://localhost:8080/health`
with curl, Postman, or an HTTP client; verify HTTP 200 and the exact JSON body without
credentials.

### Implementation for User Story 1

- [X] T003 [US1] Create `HealthController` as a plain `@RestController` in `src/main/java/com/buckr/sdddemoapp/HealthController.java` with a GET mapping for `/health` that returns the exact contract in `specs/001-health-check-endpoint/contracts/health.md` and no persistence, Actuator, authentication, or external-service dependency.
- [X] T004 [US1] Validate the running endpoint manually using the commands and expected response in `specs/001-health-check-endpoint/quickstart.md`, confirming HTTP 200, exact `{"status":"UP"}`, and unauthenticated access.

**Checkpoint**: User Story 1 is independently usable and demonstrable as the MVP.

---

## Phase 4: User Story 2 - Verify the health contract automatically (Priority: P2)

**Goal**: Add a real HTTP Rest Assured integration test and ensure the verification build
runs it.

**Independent Test**: Run `mvn verify` and confirm the integration test sends GET
`/health`, asserts HTTP 200, and asserts the exact JSON response.

### Tests for User Story 2

- [X] T005 [US2] Create `HealthControllerIT` in `src/test/java/com/buckr/sdddemoapp/HealthControllerIT.java` using `@SpringBootTest(webEnvironment = RANDOM_PORT)` and Rest Assured against the injected random port; assert HTTP 200 and the exact `{"status":"UP"}` response, citing `data-model.md` `Response value.status` and `contracts/health.md`.

### Implementation for User Story 2

- [X] T006 [US2] Run `mvn verify` and confirm `HealthControllerIT` is discovered and executed by Maven Failsafe during `integration-test` and `verify`, then rerun verification if needed.

**Checkpoint**: User Stories 1 and 2 are both independently validated, with automated HTTP
coverage enforced by the verification build.

---

## Phase 5: Polish & Cross-Cutting Concerns

**Purpose**: Complete final validation without expanding the feature scope.

- [X] T007 [P] Run the complete validation scenarios in `specs/001-health-check-endpoint/quickstart.md` and record any command or expected-output corrections in that file.
- [X] T008 Review the final diff for constitution compliance: existing package structure,
plain controller, no persistence, no external integration, no Actuator, no credentials,
and the required Failsafe configuration in `pom.xml`.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 has no prerequisites.
- **Foundational (Phase 2)**: T002 depends on T001 and blocks user stories.
- **User Story 1 (Phase 3)**: T003 and T004 depend on T002; T004 depends on T003.
- **User Story 2 (Phase 4)**: T005 depends on T001 and T003; T006 depends on T005.
- **Polish (Phase 5)**: T007 depends on T004 and T006; T008 depends on all implementation and validation tasks.

### User Story Dependencies

- **User Story 1 (P1)**: Starts after the foundational phase; no dependency on User Story 2.
- **User Story 2 (P2)**: Requires the endpoint from User Story 1 to exercise the real HTTP contract.

### Parallel Opportunities

- T001 and repository documentation review can be prepared in parallel, but only T001 is a generated implementation task.
- After T002, User Story 1 implementation (T003) can proceed independently from test-file preparation for T005, provided T005 is not executed until the endpoint exists.
- T007 and T008 can be performed in parallel after T006 if they do not edit the same file.

## Parallel Example: User Story 1

```text
Task T003: Create HealthController in src/main/java/com/buckr/sdddemoapp/HealthController.java
Task T005 preparation: Create the test skeleton in src/test/java/com/buckr/sdddemoapp/HealthControllerIT.java
```

T005 execution remains dependent on T003 because the test must exercise the implemented
endpoint.

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete T001 and T002.
2. Complete T003 and T004.
3. Stop and validate the endpoint manually with the quickstart commands.
4. Demo the unauthenticated health check as the MVP.

### Incremental Delivery

1. Add the Rest Assured dependency and confirm the Maven lifecycle.
2. Deliver User Story 1 as the minimal endpoint.
3. Add User Story 2 automated HTTP verification.
4. Run polish and cross-cutting validation.

## Notes

- Every task uses the required checkbox, sequential ID, optional `[P]` marker, story label
  where applicable, and an exact file path.
- No persistence model or WireMock stub is required because the feature has no external
  service boundary.
- Failsafe is required for the selected `*IT` naming and must be bound to `integration-test`
  and `verify` so `mvn verify` executes the integration test.

## Phase 6: Convergence

- [ ] T009 [US2] Extend `HealthControllerIT` with a Rest Assured test proving that an unsupported HTTP method such as POST to `/health` does not return the successful GET response, per FR-007 and the unsupported-method edge case (partial).


