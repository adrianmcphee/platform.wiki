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
    G --> H1["1. Complete platform functionality"]
    H1 --> H1a["Financial systems"]
    H1 --> H1b["Modularity"]
    H1 --> H1c["Testing"]
    
    G --> H2["2. Achieve excellent UX"]
    
    G --> H3["3. Prove marketplace demand"]
    H3 --> H3a["Demand in USDT and points"]
    H3 --> H3b["Focus on big tech products & startup scale-ups"]
    H3 --> H3c["Product-market fit"]
    
    G --> H4["4. Prove talent supply"]
    H4 --> H4a["Cost-efficient acquisition"]
    H4 --> H4b["Talent works for points before USD"]
    H4 --> H4c["10% platform fee goal"]
    
    G --> H5["5. Prove enterprise demand"]
    H5 --> H5a["Invoices paid"]
    H5 --> H5b["Sustained usage across use cases"]
    H5 --> H5c["Pipeline growth"]
    
    H5 --> I["Enterprise traction likely requires public market proof (1 + 2 + 3 + 4)"]

    style C fill:#a2d5f2, stroke:#000
    style D fill:#a2d5f2, stroke:#000
    style E fill:#a2d5f2, stroke:#000
    style F fill:#ffcccb, stroke:#000
    style I fill:#ffcccb, stroke:#000

```