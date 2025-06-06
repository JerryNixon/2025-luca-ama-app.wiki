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
### Question Queue
```mermaid
 flowchart TD
    A["Event Created ➜"] --> B{"Actions?"}

    %% Answering a question
    B -- "Select Question" --> C{"Answered?"}
    C -- Yes --> D["Remove from Queue"]
    C -- No --> B

    %% Pinning a question
    B -- "Select Question" --> E{"Pin to Top?"}
    E -- Yes --> F["Move to Top of Queue"]
    E -- No --> B

    %% Reordering
    B -- "Select Question → Reorder" --> G["Drag to Desired Spot"]

    %% Filtering
    B -- "Enter Keyword" --> H["Find Relevant Question"]

    %% Grouping
    B -- "Group Questions" --> I["Go to Grouping flow"]

    %% Speaker note
    B -- "add note" --> J["visible to Moderator and Presenter only"]

    %% Styling
    style A fill:#eef,stroke:#333,stroke-width:2px
    style D fill:#cfc,stroke:#333,stroke-width:2px
    style F fill:#cfc,stroke:#333,stroke-width:2px 
    style I fill:#cfc,stroke:#333,stroke-width:2px 
```