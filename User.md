# User
### Definitions:
1. question list: list for the [user]s
1. question queue: list for the [moderator] that is curated and only visible to the [moderator]
1. group: a collection of multiple similar questions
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
### Workflow
 - [Log in](https://github.com/JerryNixon/2025-luca-ama-app/wiki/Workflow%E2%80%90User#login) 
 - [Question page](https://github.com/JerryNixon/2025-luca-ama-app/wiki/Workflow%E2%80%90User#question-page-user) 
 - [Add a question](https://github.com/JerryNixon/2025-luca-ama-app/wiki/Workflow%E2%80%90User#add-a-question)