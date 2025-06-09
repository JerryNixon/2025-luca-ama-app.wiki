# Moderator

### Stories & Acceptance criteria

 - As a [moderator] I want to [create an event] so that [I can moderate questions]
   - Field: name, open date, close date.
   - Validation: name is required, max of 100 characters
   - Validation: open date is optional
   - Validation: close date must be after open date

```mermaid
flowchart LR
    id1([Click 'New'])
    id3[Edit]
    id4{Valid?}
    id5[(Save)]
    id6([End])

    id1 --> id3
    id3 --> id4
    id4 -- Yes --> id5
    id5 --> id6
    id4 -- No --> id3
```

 - As a [moderator] I want to [grant access to the event] so that [the right participants can join the AMA]
   - I can generate a link that people can use to join the AMA
   - I am automatically added to the event
```mermaid

 flowchart LR
    A([Open Event Access Settings])
    B[Generate Join Link]
    C[Moderator Auto-Added to Event]
    D([Done])

    A --> B
    A --> C
    B --> D
    C --> D 
```
 - As a [moderator] I want to [edit an event] so that [I can update event details if plans change]
   - I can edit: name, open date, close date.
   - Validation: name is required, max of 100 characters
   - Validation: open date is optional
   - Validation: close date must be after open date
```mermaid
 flowchart LR
    A([Click 'Edit Event'])
    B[Edit Name, Open/Close Date]
    C{Valid?}
    D[(Save Changes)]
    E([End])
    
    A --> B
    B --> C
    C -- Yes --> D
    D --> E
    C -- No --> B 
```
 - As a [moderator] I want to [delete the event] so that [I can remove events that are no longer needed]
   - removed from the database
   - I am prompted "are you sure?"
```mermaid
 flowchart LR
    A([Click 'Delete Event'])
    B{"Are you sure?"}
    C[Confirm Deletion]
    D[Remove Event from Database]
    E([End])
    F[Cancel]

    A --> B
    B -- Yes --> C
    C --> D
    D --> E
    B -- No --> F
    F --> E 
```
 - As a [moderator] I want to [filter questions] so that [I can quickly find relevant or high-priority questions]
   - I want to be able to filter by keywords
   - I want to be able to filter by author
   - I want to be able to sort by votes
   - I want to be able to filter by answered
```mermaid

flowchart LR
    A([Open Question Filter Panel])
    B{Choose Filter Type}
    C[Filter by Keyword]
    D[Filter by Author]
    E[Sort by Votes]
    F[Filter by Answered Status]
    G[View Filtered Results]
    H([Done])

    A --> B
    B --> C
    B --> D
    B --> E
    B --> F
    C --> G
    D --> G
    E --> G
    F --> G
    G --> H 
```
 - As a [moderator] I want to [sort questions by stars, votes, or author] in the question list so that [I can prioritize what to review].
   - Sort options must be one of: [Stars, Votes, Author]
   - Sorting must update the list immediately
```mermaid
 flowchart LR
    A([Open Sort Menu])
    B{Select Sort Option}
    C[Sort by Stars]
    D[Sort by Votes]
    E[Sort by Author]
    F[Apply Sort]
    G([Done])

    A --> B
    B --> C --> F
    B --> D --> F
    B --> E --> F
    F --> G 
```

 - As a [moderator] I want to [mark a question as answered] in the question list so that [It goes to the question answered tabs]
   - Question marked answered can be unmarked
   - If question is answered I want it to go to a tab while staying in the main one


```mermaid
 flowchart LR
    A([View Question List])
    B[Select a Question]
    C[Click Mark as Answered]
    D{Is the question on stage?}
    G[Remove from stage]
    E[Move Question to Answered Tab]
    F([Done])

    A --> B --> C --> D
    D -- Yes --> G --> E --> F
    D -- No --> E --> F 

```
 - As a [moderator] I want to [add a presenters note to a question] so that [I have context or guidance when answering]
   - I want it obvious in the UI
   - I want it to only be visible to the [moderator] and the [presenter]
   - I want an AI summary of the question
```mermaid

 flowchart LR
    A([View Question List])
    B[Select a Question]
    C[Click Add Note]
    D[Enter Note Text]
    E[Save Note]
    F[Note is Visible to Moderator & Presenter Only]
    G[AI Generates Summary of Question]
    H([Done])

    A --> B --> C --> D --> E --> F --> G --> H 
```
 - As a [moderator] I want to [add a star to a question] in the question list so that [I can highlight it as important]
   - Star toggle must reflect immediately
   - Starred questions appear in the "Stars Only" tab
```mermaid
 flowchart LR
    A([View Question List])
    B[Select a Question]
    C[Click Add Star]
    D[Question is Starred]
    E([Done])

    A --> B --> C --> D --> E 
```
 - As a [moderator] I want to [remove a star from a question] in the question list so that [it is no longer marked as important]
   - Star toggle must reflect immediately
   - Question is removed from the "Stars Only" tab
```mermaid

 flowchart LR
    A([View Question List])
    B[Select a Starred Question]
    C[Click Remove Star]
    D[Question is Unstarred]
    E([Done])

    A --> B --> C --> D --> E 
```
 - As a [moderator] I want to [stage a question] in the question list so that [it appears in the “Now Playing” section]
   - Only one question can be staged at a time
   - Staged question must appear in the "Now Playing" tab
```mermaid
flowchart LR
    A([View Question List])
    B[Select a Question]
    C[Click Stage]
    D[Replace Previous Staged Question]
    E[Question Appears in Now Playing]
    F([Done])

    A --> B --> C --> D --> E --> F 
```
 - As a [moderator] I want to [view grouped questions under a parent question] in the question list so that [I can manage them more easily].
   - Parent question must display a [+] toggle
   - Clicking [+] reveals grouped questions
```mermaid

 flowchart LR
    A([View Question List])
    B[Identify Parent Question]
    C{Is [+] Toggle Visible?}
    D[Click [+] Toggle]
    E[Reveal Grouped Questions]
    F([Done])
    G[Show Error or Do Nothing]

    A --> B --> C
    C -- Yes --> D --> E --> F
    C -- No --> G --> F 
```
 - As a [moderator] I want to [share a link to the event] so that [others can easily join]
   - I want the link to be only accessible by Microsoft tenant
   - Clicking on the link implicitly grants access to the event

### Workflows
 - [Login workflow](https://github.com/JerryNixon/2025-luca-ama-app/wiki/Workflow-%E2%80%90-Moderator)
 - [Create an event](https://github.com/JerryNixon/2025-luca-ama-app/wiki/Workflow-%E2%80%90-Moderator#create-an-event-moderator)
 - [Question Queue](https://github.com/JerryNixon/2025-luca-ama-app/wiki/Workflow-%E2%80%90-Moderator#question-queue-moderator)
 - [Grouping/filtering feature](https://github.com/JerryNixon/2025-luca-ama-app/wiki/Workflow-%E2%80%90-Moderator#question-filtering-and-grouping-moderator)


### Workflows
```mermaid
---
config:
  layout: dagre
---
flowchart TD
    A(["Find AMA Website"]) --> B(["Login Page"])
    B --> C{"Login Success?"}
    C -- No --> D{"Retries &lt; 5?"}
    D -- Yes --> B2(["Retry Login"])
    B2 --> C
    D -- No --> E(["Exit Page"])
    C -- Yes --> F(["Main Page"])
    F --> G{"What do you want to do?"}
    G -- Add a Question --> H{"Anonymous or Authenticated?"}
    H -- Anonymous --> I(["Enter Question"])
    I --> J(["Save to SQL DB as Anonymous"])
    J --> F
    H -- Authenticated --> K(["Enter Question"])
    K --> L(["Save to SQL DB as User"])
    L --> F
    G -- See Questions --> M(["Scroll & View Questions"])
    M --> N{"Upvote a Question?"}
    N -- Yes --> O(["Change Question Order"])
    N -- No --> P(["Keep Same Order"])
    O --> Q(["Continue Browsing"])
    P --> Q
    Q --> R{"Add a Question?"}
    R -- Yes --> H
    R -- No --> M
    style E fill:#fcc,stroke:#333,stroke-width:2px
    style J fill:#ffd,stroke:#555,stroke-width:2px
    style L fill:#ffd,stroke:#555,stroke-width:2px
    

```