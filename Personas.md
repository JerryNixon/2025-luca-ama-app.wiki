### definitions:
1. question list: list for the [user]s
1. question queue: list for the [moderator] that is curated and only visible to the [moderator]
1. group: a collection of multiple similar questions
# System

### Stories

 - As the [system] I want [all users to authenticate] so I can [secure the app]
    1. ❌ This has to be done
    1. ❌ That has to be done

### Workflows

 - [Login workflow](https://github.com/JerryNixon/2025-luca-ama-app/wiki/Workflow-%E2%80%90-Login)

# Engineer

### Stories

 - As the [engineer] I want to [automate deployment] so I can [ensure quality]

# User

### Stories & Acceptance Criterias

 - As a [user] I want to [join an event] so that [I can participate in the AMA]
   - I can accept the invite shared by the [moderator]
   - I can access the event via a shared link
   - Validation: I must be part of the Microsoft tenant to access
 - As a [user] I want to [log in] so I can [be authenticated]
   - I can enter my credentials and be authenticated 
 - As a [user] I want to [see the list of submitted questions] so that [I can follow the discussion]
   - I can view all questions submitted to the event by the other [users]
   - I can see who asked the question (or if it is anonymous)
   - I can see which questions are marked as answered by the [moderator]
   - I can see which questions are pinned by the [moderator]
 - As a [user] I want to [upvote questions] so that [popular questions rise to the top]
   - I can upvote any question once
   - I can remove my upvote
   - I cannot upvote my own question
 - As a [user] I want to [report questions] so that [inappropriate or irrelevant content can be reviewed and removed]
   - I can report any question that I did not submit
   - Reported questions are flagged for the [moderator] to review
   - I can select a reason for reporting (offensive, off-topic)
 - As a [user] I want to [search for questions] so that [I can avoid duplicates]
   - I can search by keyword
   - I can see similar questions grouped together
 - As a [user] I want to [edit] so that [I can correct mistakes]
   - I can edit my question before it is answered by the [moderator]
 - As a [user] I want to [delete my question] so that [I can remove the question from the question list]
   - I can delete my question before it is answered
#### should I be able to delete after it was answered?
 - As a [user] I want to [receive updates during the event] so that [I stay informed]
   - I get notified when my question is answered
   - I get notified when my question is pinned

### Workflows

# Moderator

### stories
 - As a [moderator] I want to [create an event] so that [I can moderate questions]
   - Field: name, open date, close date.
   - Validation: name is required, max of 100 characters
   - Validation: open date is optional
   - Validation: close date must be after open date
 - As a [moderator] I want to grant access to the event so that [the right participants can join the AMA]
   - I can add users to the event from the Microsoft tenant
   - I can add groups to the event from Microsoft tenant
   - I am automatically added to the event
   - User is not notified that they are being added
 - As a [moderator] I want to [edit an event] so that [I can update event details if plans change]
   - I can edit: name, open date, close date.
   - Validation: name is required, max of 100 characters
   - Validation: open date is optional
   - Validation: close date must be after open date
 - As a [moderator] I want to [delete the event] so that [I can remove events that are no longer needed]
   - removed from the database
   - I am prompted "are you sure?"
 - As a [moderator] I want to [filter questions] so that [I can quickly find relevant or high-priority questions]
   - I want to be able to filter by keywords
   - I want to be able to filter by author
   - I want to be able to sort by votes
   - I want to be able to filter by answered
 - As a [moderator] I want to [remove a question from the queue] so that [I can manage the quality of questions]
   - If a question has been answered it cannot be removed from the queue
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
# Presenter

### Acceptance criteria

### Workflows