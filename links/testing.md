# Testing and verification

Test real boundaries: deterministic unit tests, real dependency integrations, contract checks, then end-to-end flows. Use disposable environments and synthetic data; never send live customer actions from a test runner.

## Unit, property and state-machine testing

| Name | URL | Use for |
| --- | --- | --- |
| pytest | https://docs.pytest.org/ | Python test runner and fixtures |
| Hypothesis | https://hypothesis.readthedocs.io/ | Generated inputs and state-machine invariants |
| JUnit | https://junit.org/ | JVM testing |
| Kotest | https://kotest.io/ | Kotlin tests and properties |
| Vitest | https://vitest.dev/ | TypeScript and JavaScript tests |

## Integrations and API contracts

| Name | URL | Use for |
| --- | --- | --- |
| Testcontainers | https://testcontainers.com/ | Real disposable dependency containers |
| Testcontainers Python | https://github.com/testcontainers/testcontainers-python | PostgreSQL and other integration fixtures |
| Schemathesis | https://github.com/schemathesis/schemathesis | Generate API tests from OpenAPI |
| Pact | https://docs.pact.io/ | Consumer-driven contract tests |
| WireMock | https://wiremock.org/ | Controlled HTTP dependency responses |
| RESPX | https://github.com/lundberg/respx | HTTPX request mocks |
| MCP Inspector | https://github.com/modelcontextprotocol/inspector | Inspect and exercise MCP servers |

## UI and end-to-end

| Name | URL | Use for |
| --- | --- | --- |
| Playwright | https://playwright.dev/ | Browser automation and assertions |
| Maestro | https://docs.maestro.dev/ | Mobile UI flows |
| Android testing | https://developer.android.com/training/testing | Android unit and instrumentation tests |
| Paparazzi | https://github.com/cashapp/paparazzi | Android JVM screenshot tests |
| Roborazzi | https://github.com/takahirom/roborazzi | Robolectric and Compose screenshots |
| axe-core | https://github.com/dequelabs/axe-core | Automated accessibility checks |

## Performance and reliability

| Name | URL | Use for |
| --- | --- | --- |
| k6 | https://github.com/grafana/k6 | Load, stress and threshold checks |
| Locust | https://locust.io/ | Python load scenarios |
| oha | https://github.com/hatoo/oha | Quick HTTP load testing |
| Toxiproxy | https://github.com/Shopify/toxiproxy | Controlled network-fault simulation |
| coverage.py | https://coverage.readthedocs.io/ | Python coverage reports |
| Allure | https://allurereport.org/ | Structured test reports |
