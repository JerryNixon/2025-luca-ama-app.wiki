# Moderator
### definitions:
1. question list: list for the [user]s
1. question queue: list for the [moderator] that is curated and only visible to the [moderator]
1. group: a collection of multiple similar questions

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
 - As a [moderator] I want to [remove a question from the queue] so that [I can manage the quality of questions]
   - If a question has been answered it cannot be removed from the queue

```mermaid
flowchart LR
    id1([Open 'Question Queue'])
    id3[Select Question]
    id4{Remove<br/>from Queue?}
    id5[(Save)]
    id6([End])

    id1 --> id3
    id3 --> id4
    id4 -- Yes --> id5
    id4 -- No --> id3
    id5 --> id6
```

 - As a [moderator] I want to [mark a question as answered] in the queue so that [I can manage the flow of questions during the event]
   - Question marked answered can be unmarked
   - If question is answered I want it to get unpinned
 - As a [moderator] I want to [add a question to the queue] so that [attendees know which questions has been answered]
 - As a [moderator] I want to [pin a question to the top of the queue] so that [I can ensure important or missed questions are addressed]
   - If question is answered I want it to get unpinned 
 - As a [moderator] I want to [reorder the question queue] so that [I can control decide the order of questions]
   - I want to drag and drop the question in the desired order
 - As a [moderator] I want to [find similar questions in the question list] so that [I can reduce redundancy and group related topics]
   - I want this to be a semantic search 
   - I want the similar questions to be visually grouped
 - As a [moderator] I want to [group similar questions in the question list] so that [I can manage and respond to related questions more efficiently]
   - I want to create a group of similar questions in the question list
   - I want to be able to mark a whole group as answered 
   - I want to move a whole group into the queue
   - I want to move a whole group out of the queue
   - I want summary of all the questions in the question group to be automatically created
 - As a [moderator] I want to [add a presenters note to a question] so that [I have context or guidance when answering]
   - I want it obvious in the UI
   - I want it to only be visible to the [moderator] and the [presenter]
   - I want an AI summary of the question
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