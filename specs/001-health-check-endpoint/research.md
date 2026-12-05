# Research: Custom Health-Check Endpoint

## Decision: Use an in-process Spring Boot HTTP integration test under Failsafe

**Decision**: Use `@SpringBootTest(webEnvironment = RANDOM_PORT)` and issue the request
with Rest Assured using the injected random port. Name the test `HealthControllerIT` in the normal test source set and configure Maven
Failsafe to execute its `integration-test` and `verify` goals.

**Rationale**: This starts the application in the test JVM, exercises a real HTTP request,
avoids fixed-port conflicts, and requires no process orchestration or readiness polling. It satisfies the Rest Assured and `mvn verify` requirements while making the integration
test boundary explicit.

**Alternatives considered**:

- Maven Failsafe with a packaged application and `spring-boot:start`/`stop`: rejected for
  this minimal endpoint because it adds lifecycle, readiness, port, and shutdown complexity.
- Surefire with a `*Test` class: rejected because the requested test is explicitly an
  integration test and the `*IT` naming convention makes its lifecycle unambiguous.
- MockMvc or Rest Assured MockMvc: rejected because the requirement is an HTTP integration
  test, not only a mocked web-layer test.
- Testcontainers or WireMock: rejected because the endpoint has no persistence or external
  service dependency.

## Decision: Add Rest Assured as an explicit test dependency

**Decision**: Add `io.rest-assured:rest-assured:5.5.6` with test scope. Do not add a second
Spring Boot test starter.

**Rationale**: The repository's existing Web MVC test starter supplies the Spring test
framework and JUnit support. Rest Assured is not managed by the Spring Boot dependency BOM,
so the version must be explicit. Maven Central reports 5.5.6 as the selected artifact version
used for this plan; compilation and verification remain the implementation gate.

**Alternatives considered**:

- Boot-native `TestRestTemplate` or `RestTestClient`: rejected because the feature explicitly
  requires Rest Assured.
- An unversioned Rest Assured dependency: rejected because reproducible dependency versions
  are required.

## Decision: Add Maven Failsafe for the `*IT` test

**Decision**: Add the Maven Failsafe plugin to `pom.xml` with explicit `integration-test` and
`verify` goal bindings. Use its standard `*IT` discovery for `HealthControllerIT`.

**Rationale**: The user selected the `*IT` naming convention, and Failsafe makes the
integration-test lifecycle explicit while ensuring the test runs under `mvn verify`. The
Spring Boot context still starts in-process on a random port, so no packaged process,
readiness polling, or fixed port is required.

**Alternative considered**:

- Surefire with a `*Test` class: rejected because it would not preserve the requested `IT`
  naming convention or the explicit integration-test lifecycle.

