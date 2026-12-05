# Research: Custom Health-Check Endpoint

## Decision: Use an in-process Spring Boot HTTP integration test under Surefire

**Decision**: Use `@SpringBootTest(webEnvironment = RANDOM_PORT)` and issue the request
with Rest Assured using the injected random port. Keep the test in the normal test source
set with a `*Test` or `*Tests` name so Maven Surefire executes it during `test`, which is
included by `mvn verify`.

**Rationale**: This starts the application in the test JVM, exercises a real HTTP request,
avoids fixed-port conflicts, and requires no process orchestration or readiness polling. It
satisfies the Rest Assured and `mvn verify` requirements with the fewest moving parts.

**Alternatives considered**:

- Maven Failsafe with a packaged application and `spring-boot:start`/`stop`: rejected for
  this minimal endpoint because it adds lifecycle, readiness, port, and shutdown complexity.
- Failsafe with an in-process `*IT` test: valid if the project later separates unit and
  integration suites, but unnecessary when Surefire already runs the test during `verify`.
- MockMvc or Rest Assured MockMvc: rejected because the requirement is an HTTP integration
  test, not only a mocked web-layer test.
- Testcontainers or WireMock: rejected because the endpoint has no persistence or external
  service dependency.

## Decision: Add Rest Assured as an explicit test dependency

**Decision**: Add `io.rest-assured:rest-assured:5.5.2` with test scope. Do not add a second
Spring Boot test starter.

**Rationale**: The repository's existing Web MVC test starter supplies the Spring test
framework and JUnit support. Rest Assured is not managed by the Spring Boot dependency BOM,
so the version must be explicit. Maven Central reports 5.5.2 as the current artifact version
used for this plan; compilation and verification remain the implementation gate.

**Alternatives considered**:

- Boot-native `TestRestTemplate` or `RestTestClient`: rejected because the feature explicitly
  requires Rest Assured.
- An unversioned Rest Assured dependency: rejected because reproducible dependency versions
  are required.

## Decision: Do not add Maven Failsafe

**Decision**: Do not add Failsafe in the initial implementation. The test will use Surefire's
standard test phase and therefore execute as part of `mvn verify`.

**Rationale**: Failsafe is only required if integration tests are intentionally separated into
an `integration-test`/`verify` lifecycle with `*IT` naming or packaged-application testing.
Adding it now would violate the minimal-solution constraint without increasing coverage.

**Fallback**: If implementation uses `*IT` naming or verification proves the selected test is
not executed by `verify`, add Maven Failsafe with explicit `integration-test` and `verify`
goal bindings and update the tasks accordingly.
