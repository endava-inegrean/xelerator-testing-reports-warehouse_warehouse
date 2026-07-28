# Repositories

## xelerator_bdd_tests

- **Path**: `C:\Users\inegrean\PGX\xelerator_bdd_tests`
- **Purpose**: Automation/BDD test framework, used for reporting purposes
- **Stack**: TypeScript, Playwright, playwright-bdd (Cucumber/Gherkin), MongoDB, PostgreSQL, ClickHouse
- **Relation to this warehouse**: Source of test execution results/reports consumed by this Testing Reports Warehouse. Integrated with Jira and Confluence.

```mermaid
graph LR
    A[xelerator_bdd_tests] -- test results/reports --> B[xelerator_testing_reports_warehouse]
    A -- traceability --> C[Jira]
    B -- reporting --> D[Confluence]
```
