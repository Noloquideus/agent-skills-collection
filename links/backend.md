# Backend and API development

Frameworks and building blocks for production services. Prefer the stack already used by the target project; add new infrastructure only when it solves an explicit problem.

## Python frameworks and contracts

| Name | URL | Use for |
| --- | --- | --- |
| FastAPI | https://fastapi.tiangolo.com/ | Typed HTTP APIs and automatic OpenAPI |
| Starlette | https://www.starlette.io/ | ASGI building blocks and streaming |
| Litestar | https://docs.litestar.dev/ | Typed ASGI applications |
| Django | https://docs.djangoproject.com/ | Full-stack web services, admin and ORM |
| Pydantic | https://docs.pydantic.dev/ | Data validation and JSON schemas |
| HTTPX | https://www.python-httpx.org/ | Sync and async HTTP clients |
| SQLAlchemy | https://docs.sqlalchemy.org/ | SQL toolkit and ORM |
| Alembic | https://alembic.sqlalchemy.org/ | Versioned SQLAlchemy migrations |
| asyncpg | https://github.com/MagicStack/asyncpg | Asynchronous PostgreSQL driver |

## Other service stacks

| Name | URL | Use for |
| --- | --- | --- |
| Spring Boot | https://spring.io/projects/spring-boot | JVM web services |
| Ktor | https://ktor.io/ | Kotlin server and client |
| ASP.NET Core | https://learn.microsoft.com/en-us/aspnet/core/ | C# APIs and web applications |
| NestJS | https://docs.nestjs.com/ | TypeScript modular backend |
| Axum | https://github.com/tokio-rs/axum | Rust async web services |
| Gin | https://gin-gonic.com/ | Go HTTP routing |

## API standards and communication

| Name | URL | Use for |
| --- | --- | --- |
| OpenAPI | https://spec.openapis.org/ | HTTP API contracts |
| JSON Schema | https://json-schema.org/ | Structured schemas and validation |
| gRPC | https://grpc.io/ | Typed RPC and streaming |
| AsyncAPI | https://www.asyncapi.com/ | Event-driven API contracts |
| RFC 9457 | https://www.rfc-editor.org/rfc/rfc9457 | HTTP problem details |
| CloudEvents | https://cloudevents.io/ | Common event envelope |

## Jobs and workflows

| Name | URL | Use for |
| --- | --- | --- |
| Celery | https://docs.celeryq.dev/ | Distributed Python task queues |
| Dramatiq | https://dramatiq.io/ | Python background processing |
| Temporal | https://docs.temporal.io/ | Durable workflow execution |
| APScheduler | https://apscheduler.readthedocs.io/ | Scheduled Python jobs |
| Tenacity | https://tenacity.readthedocs.io/ | Bounded, explicit retry policies |
