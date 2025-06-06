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
## Create an event [moderator]
```mermaid


 flowchart TD
    A["Login Flow ➜"] --> B{"Create New Event or Use Existing?"}
    
    B -- "Create New Event" --> C["Enter Event Details"]
    C --> D{"Share Event?"}
    D -- "Send Link" --> E["Generate and Share Link"]
    D -- "Add People" --> F["Add Users/Groups"]
    E --> G["Go to Question Page"]
    F --> G

    B -- "Use Existing Event" --> H["Select Existing Event"]
    H --> D
    H --> G

    %% Styling
    style A fill:#eef,stroke:#333,stroke-width:2px
    style G fill:#cfc,stroke:#333,stroke-width:2px 
```
### Question queue [Moderator]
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
### Question filtering and Grouping [Moderator]
```mermaid
 flowchart TD
    A(["Question List"]) --> B{"Action?"}
    
    %% Filtering
    B -- "Filter" --> C(["By Keyword / Author / Votes / Answered"])
    
    %% Semantic Search
    B -- "Semantic Search" --> D(["Find Similar Questions"])
    D --> E(["Group Visually"])
    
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
or 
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