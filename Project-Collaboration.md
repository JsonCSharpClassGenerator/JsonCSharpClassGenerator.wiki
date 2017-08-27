(Draft)

Let's use the following simple rules to help easing Project Collaboration. 

# Head or branch 

- If the changes are simple and can be submitted in a single commit, then working on the git head is simple and OK.
- If the changes are complicated, or it is taking long and involves more than a single commit, then it is highly recommended to work in git branch. 
- The above is just a rule of thumb, which route to take is also affected by the following consideration. 

# Communication

- Let's use the "[Enhancement](../projects/1)" [GitHub project boards](https://help.github.com/articles/tracking-the-progress-of-your-work-with-project-boards/) to communicate our plans and work progress. The basic work flow is 
  * [Adding plans as notes to a project board](https://help.github.com/articles/adding-notes-to-a-project-board/) first. Add new ideas to the _top_ of the "TODO" list. 
  * When the work is about to start, [Converting a note to an issue](https://help.github.com/articles/adding-notes-to-a-project-board/#converting-a-note-to-an-issue), and notify everyone in the GitHub issue that you're starting to work on it. 
  * Then move it from "TODO" stage to "Ready" stage and start working on it ("In Progress").
  * This way we can have a clear idea who is working on what, so as to avoid collision. I.e., if there is only one Enhancement issue being worked on, then we can work on the head instead, if everyone OK with it. 
  * After the enhancement is done, close the issue, and move the item in the project boards from the "In Progress" stage as "Done". Move the just finished item to the _top_ of the "Done" list. 

