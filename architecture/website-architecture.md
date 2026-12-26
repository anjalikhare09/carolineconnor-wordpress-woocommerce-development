# Website architecture

[Back to project](../README.md) · [Live website](https://carolineconnor.com.au/)

## Conceptual architecture

The diagram represents a high-level interpretation of the supplied homepage and technology detection screenshots. It is not a verified server topology or source-code audit.

```mermaid
flowchart TD
    A[Website visitor] --> B[Public WordPress website]
    B --> C[Services and courses navigation]
    B --> D[Blog and contact navigation]
    B --> E[WordPress application]
    E --> F[PHP runtime]
    F --> G[MySQL database]
    E --> H[WooCommerce detected]
    E --> I[ElementsKit detected]
    B -.-> J[Google Analytics and Tag Manager detected]
    B -.-> K[Trustindex detected]
```

## Component boundaries

- **Presentation:** Public pages and navigation; JavaScript libraries were detected.
- **Application:** WordPress and WooCommerce; the specific commerce configuration is not confirmed.
- **Data:** MySQL detected; schema and access controls are not available for review.
- **Delivery:** LiteSpeed and HTTP/3 detected; hosting topology is unknown.
- **External services:** Analytics and review technologies detected; exact data flows and ownership are not verified.

See [technology overview](../docs/technology-overview.md) for evidence and limitations.
