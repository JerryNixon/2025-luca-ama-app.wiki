# Flowcharts
## Login

```mermaid
flowchart TD
    A(["Find AMA Website"]) --> B(["Login Page"])
    B --> C{"Login Success?"}
    C -- Yes --> D["Main Page"]
    C -- No --> E{"Retries < 5?"}
    E -- Yes --> F(["Retry Login"])
    F --> C
    E -- No --> G["Exit Page"]

    %% Styling for clarity
    style G fill:#fcc,stroke:#333,stroke-width:2px
    style D fill:#cfc,stroke:#333,stroke-width:2px
```
### Event Dashboard
```mermaid
 flowchart TD
    A[Main Page] --> B[Access Event Dashboard]
    B --> C[Display Event Name]
    B --> D[Display Open and Close Dates]
    B --> E[Display List of Moderators]
    B --> F[Display List of Participants]
    C --> G[Presenter Reviews Details]
    D --> G
    E --> G
    F --> G
    G --> H[Question list] 
    %% Styling for clarity
    style H fill:#cfc,stroke:#333,stroke-width:2px
```