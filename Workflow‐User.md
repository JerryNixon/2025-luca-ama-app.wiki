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
### Question page [User]
```mermaid
 flowchart TD
    A["Main Page"] --> B["See Questions"]
    B --> C["Scroll & View"]
    B --> D["Search"]

    %% Direct actions from both Scroll & View and Search
    C --> E["Upvote a Question"]
    C --> F["Report a Question"]
    C --> G["Add a Question"]

    D --> E
    D --> F
    D --> G

    %% Optional: return to browsing or main page
    G --> H["Go to Add Question Flow"]
    E --> I["Continue Browsing"]
    F --> I

    %% Styling
    style A fill:#eef,stroke:#333,stroke-width:2px
    style H fill:#cfc,stroke:#333,stroke-width:2px 
```
### Add a question
```mermaid

 flowchart TD
    A["User Chooses to Add a Question"] --> B{"Anonymous or Authenticated?"}
    
    B -- "Anonymous" --> C["Enter Question"]
    C --> D["Save to DB as Anonymous"]
    
    B -- "Authenticated" --> E["Enter Question"]
    E --> F["Save to DB as User"]

    D --> G["Return to Main Page"]
    F --> G

    %% Styling
    style A fill:#eef,stroke:#333,stroke-width:2px
    style G fill:#cfc,stroke:#333,stroke-width:2px 
```