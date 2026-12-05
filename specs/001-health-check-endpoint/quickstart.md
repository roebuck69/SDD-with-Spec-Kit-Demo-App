# Health Check Quickstart

## Prerequisites

- Java 17
- Maven available as `mvn` or the repository Maven wrapper as `./mvnw`

## Run the application

From the repository root:

```text
mvn spring-boot:run
```

Use the configured application port, which is the default port unless the project
configuration changes it.

## Verify manually

In another terminal:

```text
curl -i http://localhost:8080/health
```

Expected response:

```text
HTTP/1.1 200
Content-Type: application/json

{"status":"UP"}
```

The same request can be made with Postman or any HTTP client without credentials.

## Run automated verification

```text
mvn verify
```

The build MUST execute the Rest Assured HTTP integration test, which verifies HTTP 200 and
the exact `{"status":"UP"}` response. If the implementation deliberately separates
integration tests into a Failsafe `*IT` suite, use the configured equivalent lifecycle and
update this guide accordingly; the minimal plan uses Surefire and needs no Failsafe plugin.
