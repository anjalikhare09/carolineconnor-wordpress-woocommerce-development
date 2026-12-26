# Project-specific workflow

[Back to project](../README.md) · [Live website](https://carolineconnor.com.au/)

## Conceptual development and maintenance workflow

This is a recommended representation of the confirmed development and ongoing maintenance scope, not a historical log or verified internal procedure.

```mermaid
flowchart TD
    A[Client website requirement] --> B[Review affected pages and functionality]
    B --> C[WordPress development or customization]
    C --> D[Review relevant plugins and WooCommerce dependencies]
    D --> E[Check page layout and affected user journeys]
    E --> F{Issue found?}
    F -->|Yes| C
    F -->|No| G[Coordinate release]
    G --> H[Ongoing maintenance]
    H --> A
```

## Suggested maintenance checks

- Review affected service, course, blog and contact pages after changes.
- Check navigation and responsive layouts on representative screen sizes.
- Review plugin compatibility and relevant WooCommerce functionality before updates.
- Check analytics or review widgets when changes affect them.
- Coordinate backups, release approval and rollback readiness with the client where applicable.

These are suggested checks, not claims that specific tests or operational controls have been completed. See [quality and scope](../docs/quality-and-scope.md).
