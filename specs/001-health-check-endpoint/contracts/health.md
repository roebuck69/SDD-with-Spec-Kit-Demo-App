# Health Check HTTP Contract

## Request

- **Method**: `GET`
- **Path**: `/health`
- **Authentication**: None
- **Request body**: None

## Successful response

- **Status**: `200 OK`
- **Content type**: JSON
- **Body**:

```json
{"status":"UP"}
```

The body MUST contain exactly one property, `status`, whose value is the string `UP`.

## Unsupported methods

Methods other than `GET` are outside the successful contract and MUST NOT return the
successful health response.

## Non-functional constraints

The response is produced directly by the application. It MUST NOT depend on Spring Boot
Actuator, persistence, authentication, or an external service.
