```mermaid
flowchart TD
    A["Current State: Enterprise Pilot Ready Platform"]
    A --> B["Raise Ready Criteria Combinations"]
    
    B --> C["Combination 1: 1 + 2 + 3 + 4"]
    B --> D["Combination 2: 1 + 2 + 5"]
    A --> E["Current State + Enterprise Demand (5)"]

    C --> F["Investable State"]
    D --> F
    E --> F
    
    G["Platform Progress Requirements"]

    %% Instead of child nodes, make each requirement a direct sibling node
    G --> H1["Requirement 1: Platform functionality complete"]
    G --> H2["Requirement 2: Excellent UX"]
    G --> H3["Requirement 3: Marketplace demand proven"]
    G --> H4["Requirement 4: Talent supply proven"]
    G --> H5["Requirement 5: Enterprise demand proven"]
    
    H5 --> I["Note: Enterprise traction likely requires public market proof (1 + 2 + 3 + 4)"]

    style C fill:#a2d5f2, stroke:#000
    style D fill:#a2d5f2, stroke:#000
    style E fill:#a2d5f2, stroke:#000
    style F fill:#ffcccb, stroke:#000
    style I fill:#ffcccb, stroke:#000


```