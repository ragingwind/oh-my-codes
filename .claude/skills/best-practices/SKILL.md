# Best Practices Skill

Language, framework, and infrastructure best practices with detailed reference guides.

## Overview

This skill provides best-practice guidelines organized by domain. Each domain has a dedicated guide in the `guides/` subdirectory.

## Guides

| Guide | Covers |
|-------|--------|
| [languages.md](guides/languages.md) | TypeScript, Python, Go, Rust, Kotlin, Java 21 |
| [frameworks.md](guides/frameworks.md) | React/Next.js, FastAPI, Express, NestJS, Spring Boot, Vue, Svelte, Supabase |
| [infrastructure.md](guides/infrastructure.md) | Docker, AWS, PostgreSQL, Redis, Kafka, Airflow, dbt, Spark, Snowflake |

## Usage

```
/best-practices [language|framework|infrastructure] [specific topic]
```

Examples:
```
/best-practices typescript
/best-practices react
/best-practices docker
/best-practices postgres indexing
/best-practices kafka partitioning
```

## How It Works

1. Detect project stack from config files (package.json, requirements.txt, go.mod, Cargo.toml, etc.)
2. Load relevant guide(s) from `guides/`
3. Apply best practices to the current task context
4. Report findings with file:line references

## Delegation

| Domain | Agent |
|--------|-------|
| Implementation (language/framework/infra) | builder |
| Code quality review | reviewer |
