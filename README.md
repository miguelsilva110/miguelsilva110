# Miguel Silva

Senior Software Engineer · Java / Golang

I build backend services and the tools around them: APIs, event-driven systems with Kafka, and developer tooling. Mostly Java/Spring and Go at work; Rust and TypeScript for side projects.

## Projects

- **[kafka-go-consumer](https://github.com/miguelsilva110/kafka-go-consumer)**: Go Kafka consumer framework used in production services: retry and dead letter topics, scheduled retries with partition pause/resume, per-partition concurrency, OpenTelemetry traces and metrics. Companion libs: [multitenancy-core](https://github.com/miguelsilva110/multitenancy-core) and [multitenancy-kafka](https://github.com/miguelsilva110/multitenancy-kafka) (tenant-aware consumer middleware).

- **[call-trail](https://github.com/miguelsilva110/call-trail)**: desktop app (Rust, Tauri, Svelte) for reviewing GitLab merge requests by execution flow instead of file by file. It parses Java/Spring and Go with tree-sitter, follows calls from each changed method to its entry points (REST, Kafka listeners, schedulers), and groups related changes into flows.
- **[app-compras](https://github.com/miguelsilva110/app-compras)**: offline-capable PWA for comparing grocery prices across stores and planning the shopping list. Cloudflare Workers (Hono) + D1, React, Google sign-in, shared groups, price history, barcode scanning.

## Stack

Java · Spring Boot · Go · Kafka · PostgreSQL · Rust · TypeScript · Docker · CI/CD
