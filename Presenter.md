# Presenter
### definitions:
1. question list: list for the [user]s
1. question queue: list for the [moderator] that is curated and only visible to the [moderator]
1. group: a collection of multiple similar questions

### Stories & Acceptance criteria 
 - As a [presenter] I want to [view the event details] so that [I understand the context and schedule of the AMA]
   - I can see the event name, open date, and close date
   - I can see the list of moderators and participants
```mermaid
 flowchart LR
    A([Main Page])
    subgraph ev [ ]
    B[Open Event]
    C[Show Name]
    D[Show Dates]
    end
    E[[Question List]]
    
    
    A --> B
    B --> C
    B --> D
    C --> E
    D --> E
 ```
 - As a [presenter] I want to [see the list of submitted questions] so that [I can help the [moderator]]
   - I can view all submitted questions
   - I can see which questions are marked as answered, stared
```mermaid
 flowchart LR
    start([Main Page])
    subgraph Open [ ]
    open[Open Event]
    list[[Question List]]
    end
    subgraph workflow [ ]
    mark[Show Answered/Starred Tags]
    end
    stop([Stop])

    start --> open --> list --> mark --> stop 
```
 - As a [presenter] I want to [see presenter notes on questions] so that [I can understand moderator guidance or context]
   - I can view notes added by [moderators]
   - Notes are only visible to presenters and moderators
   - Notes are clearly distinguished from public content
```mermaid
 flowchart LR
    start([Main Page])
    open[Open Event]
    subgraph List [ ]
    list[[Question List]]
    note[Show Moderator Notes]
    end
    stop([Stop])

    start --> open --> list --> note --> stop 
```
 - As a [presenter] I want to [mark a question as answered] so that [I can help manage the flow of the session]
   - I can mark or unmark a question as answered
   - If question is answered I want it to go to a tab while staying in the main one
```mermaid
flowchart LR
    A([Question List])
    subgraph answ [ ]
    B[Select Question]
    C[Mark as Answered]
    end
    subgraph stage [ ]
    D{Question on stage?}
    G[Remove from stage]
    end
    subgraph tab [ ]
    E[To Answered Tab]
    end
    F([Done])

    A --> B --> C --> D
    D -- Yes --> G --> E --> F
    D -- No --> E --> F 
```


 - As a [presenter] I want to [filter and search questions] so that [I can quickly find relevant ones to address]
   - I can filter by keyword, vote count, or answered status
   - I can search by keyword or author
```mermaid

flowchart LR
    A([Question Filter Panel])
    B{Filter by}
    subgraph filt [ ]
    C[Keyword]
    D[Author]
    E[Answered Status]
    end
    G([Done])

    A --> B
    B --> C
    B --> D
    B --> E
    C --> G
    D --> G
    E --> G
    
   
```
 - As a [Presenter] I want to [sort questions by stars, votes, or author] in the question list so that [I can recommend next question].
   - Sort options must be one of: [Stars, Votes, Author]
   - Sorting must update the list immediately
```mermaid
 flowchart LR
    A([Open Sort Menu])
    B{Sort by}
    subgraph sot [ ]
    C[Stars]
    D[Votes]
    E[Author]
    F[Apply Sort]
    end
    G([Done])

    A --> B
    B --> C --> F
    B --> D --> F
    B --> E --> F
    F --> G 
```
 - As a [presenter] I want to [add private notes to myself] so that [I can keep track of talking points or reminders]
   - Notes are only visible to me
   - Notes are attached to specific questions
```mermaid

 flowchart LR
    A([Question List])
    subgraph select [ ]
    B[Select Question]
    C[Add Note]
    D[Enter Note Text]
    E[(Save Note)]
    end
    F[Visible Presenter Only]
    G([Done])

    A --> B --> C --> D --> E --> F --> G

```

### Flowcharts
 - [Login](https://github.com/JerryNixon/2025-luca-ama-app/wiki/Workflow%E2%80%90Presenter#login)
 - [Event Dashboard](https://github.com/JerryNixon/2025-luca-ama-app/wiki/Workflow%E2%80%90Presenter#event-dashboard)
 - [Group/Filer Questions](https://github.com/JerryNixon/2025-luca-ama-app/wiki/Workflow%E2%80%90Presenter#question-filtering-and-group)
 - [Real time update](https://github.com/JerryNixon/2025-luca-ama-app/wiki/Workflow%E2%80%90Presenter#real-time-updates)


