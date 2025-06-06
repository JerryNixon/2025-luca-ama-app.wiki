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
### Question filtering and group
```mermaid
 flowchart TD
    A(["Question List"]) --> B{"Action?"}
    
    %% Filtering
    B -- "Filter" --> C(["By Keyword / Author / Votes / Answered"])
    
    %% Semantic Search
    B -- "Semantic Search" --> D(["Find Similar Questions"])
    D --> E(["Group Visually"])
    E --> F

    %% Grouping
    B -- "Group" --> F(["Create Group"])
    F --> G(["Move In/Out of Queue"])
    F --> H(["Mark Group as Answered"])
    F --> I(["Generate Summary"])
    H --> J(["Group Removed from Queue"])
    J --> B

    %% Styling
    style A fill:#eef,stroke:#333,stroke-width:2px
    style J fill:#cfc,stroke:#333,stroke-width:2px 

```
### Real time updates
```mermaid
 flowchart TD
    A[Start] --> B[Open or Stay on Question Queue Page]
    B --> C[System Monitors for Updates]
    C --> D{Update Detected?}
    D -->|Yes| E[New Questions Added]
    D -->|Yes| F[Questions Removed]
    D -->|Yes| G[Questions Reordered]
    E --> H[Queue Updates Automatically]
    F --> H
    G --> H
    H --> I[Presenter Sees Updated Queue]
    I --> J[Presenter Stays in Sync with Moderator]
    J --> K[Done]
    D -->|No| L[Wait for Next Update]
    L --> C 
```