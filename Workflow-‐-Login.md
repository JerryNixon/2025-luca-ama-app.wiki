# Flowcharts
##Login

```mermaid
flowchart TD
    A["Find AMA Website"] --> B["Login Page"]
    B --> C{"Login Success?"}
    C -- Yes --> D["Main Page"]
    C -- No --> E{"Retries < 5?"}
    E -- Yes --> F["Retry Login"]
    F --> C
    E -- No --> G["Exit Page"]

    %% Styling for clarity
    style G fill:#fcc,stroke:#333,stroke-width:2px
    style D fill:#cfc,stroke:#333,stroke-width:2px
```