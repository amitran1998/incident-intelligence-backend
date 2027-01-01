# Incident Intelligence Backend

Java/Spring Boot service responsible for log ingestion, persistence, deterministic anomaly detection, incident lifecycle management and AI-assisted investigation.

## Responsibilities

- Accept and validate structured log batches.
- Persist events and query them efficiently.
- Evaluate configurable detection rules.
- Correlate signals and deduplicate incidents.
- Expose incident, service-health and analysis APIs.
- Call an LLM through an isolated AI adapter.
- Expose health and operational metrics.

## Technology

- Java 25
- Spring Boot 4.x (recommended for native Java 25 support) or Spring Boot 3.5.5+
- Spring Web
- Spring Data JPA or JDBC (choose based on query/control needs)
- Oracle Cloud Autonomous Database (optional local Oracle Database Free for offline development)
- Oracle JDBC driver (`ojdbc17`, certified for JDK 17+) and optional `ucp17`
- Flyway (with `flyway-database-oracle`) or Liquibase for migrations (choose one)
- Bean Validation
- Spring Boot Actuator and Micrometer (health/readiness endpoints and operational metrics)
- Spring AI or a provider-specific adapter
- JUnit 5, Mockito and Testcontainers (`org.testcontainers:oracle-free`)

## Suggested package structure

```text
com.example.incident
├── api/
│   ├── controller/
│   └── dto/
├── ingestion/
│   ├── validation/
│   └── service/
├── detection/
│   ├── rule/
│   └── engine/
├── incident/
│   ├── domain/
│   ├── service/
│   └── repository/
├── analysis/
│   ├── ai/
│   └── prompt/
├── observability/
└── config/
```

## Proposed API

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/logs/batch` | Validate and ingest log events |
| GET | `/api/incidents` | List incidents; support pagination and filters |
| GET | `/api/incidents/{id}` | Return incident and evidence |
| PATCH | `/api/incidents/{id}/status` | Update lifecycle status |
| POST | `/api/incidents/{id}/analysis` | Generate or refresh advisory analysis |
| GET | `/api/services/health` | Return service health summary |

Example batch request:

```json
{
  "events": [
    {
      "eventId": "evt-000001",
      "timestamp": "2026-12-31T10:15:30Z",
      "service": "payment-service",
      "environment": "local",
      "level": "ERROR",
      "traceId": "abc123",
      "message": "Database connection timeout",
      "responseTimeMs": 5000,
      "statusCode": 500
    }
  ]
}
```

Use a stable `eventId` where possible. Define maximum batch size, validation rules and partial-versus-atomic batch behaviour explicitly.

## Initial domain model

- `LogEvent`
- `Incident`
- `IncidentEvent`
- `IncidentAnalysis`

Suggested incident states: `OPEN`, `ACKNOWLEDGED`, `RESOLVED`.

Suggested severity values: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.

## Detection approach

Start with transparent rules rather than ML:

- Error count or error ratio exceeds a threshold in a rolling window.
- Response latency exceeds a configured threshold.
- Repeated timeout messages occur for one service.
- Service health signals indicate unavailability.

Make thresholds configurable. Ensure the same active condition does not create a new incident for every evaluation cycle. A deterministic deduplication key could combine service, rule identifier and condition window.

## AI integration

The AI component should receive a compact evidence package, not an unrestricted database dump.

Recommended response fields:
- `summary`
- `probableCauses`
- `supportingEventIds`
- `recommendedChecks`
- `confidenceLabel`
- `limitations`

Treat generated causes as hypotheses. Validate the response schema, enforce timeouts, handle rate limits and retain a non-AI fallback. Never execute remediation based on model output.

## Reliability and performance

- Idempotent event ingestion.
- Incident deduplication.
- Bounded retry with exponential backoff and jitter for transient downstream errors.
- Pagination and query limits.
- Database indexes based on measured access patterns.
- UTC timestamps.
- Request validation and consistent error responses.
- Metrics for ingestion rate, rejected events, detection duration and AI failures.

Do not claim exactly-once delivery. Explain the actual idempotency and transaction boundaries.

## Configuration

Use environment variables for database and AI provider configuration (for example `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, and optional `TNS_ADMIN` if using an Oracle Cloud mTLS wallet). Keep wallet files and local secrets untracked outside git (`.env`), and provide `.env.example` with placeholders only.

## Run locally

```bash
./mvnw spring-boot:run
```

Ensure Oracle Cloud Autonomous Database is reachable (via TLS or wallet) or start local Oracle Database Free first using the platform repository's Docker Compose setup. Check the actual Maven wrapper and application profile names in the repository.

## Tests

```bash
./mvnw test
```

Recommended test layers:
- Unit tests for detection rules and deduplication.
- Repository tests for persistence and indexes/query behaviour.
- API integration tests for validation and error handling.
- Testcontainers tests against Oracle Database Free (`org.testcontainers:oracle-free`).
- AI adapter tests using a stubbed provider; do not make normal CI depend on a paid LLM API.

## MVP acceptance criteria

- Valid log batches are persisted.
- Invalid payloads are rejected with useful errors.
- A failure scenario creates an incident.
- Repeated signals do not create duplicate active incidents.
- Incident details include supporting evidence.
- AI provider failure does not break core incident operations.
