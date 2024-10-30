```mermaid
flowchart TD
    A["Current State: Enterprise Pilot Ready Platform"]
    A --> B["Raise Ready Criteria Combinations"]
    
    B --> C["Combination 1: 1 + 2 + 3 + 4"]
    B --> D["Combination 2: 1 + 2 + 5"]
    A --> E["Current State + 5 (Enterprise Demand)"]

    C --> F["Investable State"]
    D --> F
    E --> F
    
    G["Platform Progress Requirements"]
    G --> H1["1. Complete platform functionality (financial systems, modularity, testing)"]
    G --> H2["2. Excellent UX"]
    G --> H3["3. Marketplace demand proof (USDT & points, big tech products, product-market fit)"]
    G --> H4["4. Talent supply proof (cost-efficient acquisition, points-to-USD transition, 10% fee)"]
    G --> H5["5. Enterprise demand (paid invoices, sustained usage, pipeline growth)"]
    
    H5 --> I["Enterprise traction likely requires public market proof (1 + 2 + 3 + 4)"]

    style C fill:#a2d5f2, stroke:#000
    style D fill:#a2d5f2, stroke:#000
    style E fill:#a2d5f2, stroke:#000
    style F fill:#ffcccb, stroke:#000
    style I fill:#ffcccb, stroke:#000

```