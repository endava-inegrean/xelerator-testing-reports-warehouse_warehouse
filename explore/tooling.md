# Tooling & Tech Stack

## Primary Language

- TypeScript (`^5.9.3`)

## Frameworks & Runtimes

- **Playwright** (`@playwright/test` `1.61.0`) — test execution engine
- **playwright-bdd** (`^9.2.0`) — Cucumber/Gherkin BDD layer on top of Playwright
- Node.js

## Databases & Storage

- **MongoDB** (`mongodb` `^6.21.0`)
- **PostgreSQL** (`pg` `^8.16.0`)
- **ClickHouse** (`@clickhouse/client` `^1.18.2`)

## Testing Frameworks & Build Tools

- Playwright Test Runner + playwright-bdd (Gherkin feature files, step definitions)
- `multiple-cucumber-html-reporter` (`^3.10.0`) for HTML test reports
- ESLint (`^9.39.1`) + `typescript-eslint` for linting
- Prettier for formatting
- Husky for git hooks
- Jenkins (`Jenkinsfile`) for CI

## Integrations

- **Jira** — planned integration for test/issue traceability
- **Confluence** — planned integration for documentation/reporting

## Excluded Technologies

- None specified yet.
