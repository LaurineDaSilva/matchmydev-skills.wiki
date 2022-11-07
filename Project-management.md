# 1. SCRUM methodology
 
## __What is Scrum ?__

Scrum is a framework for project management based on iterative and incremental processes. It is a specific set of roles, artefacts and rituals used to implement projects based on the Agile development methodology. 
![Scrum process schema](https://www.jolipixel.fr/wp-content/uploads/2020/04/SCRUM-2.jpg)

## __Why do we use Scrum ?__

We choose SCRUM because it is designed to satisfy the client's need through an environment of transparency, collective responsibility and continuous progress.

## __Scrum Artifacts__

### Product Backlog
The Product Backlog is a list of functionalities (user stories) expected in the product. The list is ordered according to the main priorities. It is meant to be adapted by the PO during the projet following  feedback of the stakeholders.

### Sprint Backlog
>The Sprint Backlog is the part of the product backlog that the team will work on during the sprint. It is broken down into a list of tasks in process or to be done in order to be able to deliver the increment on time. 
The sprint backlog is often presented as a task board with the following columns:
* To-Do
* Doing
* To Verify
* Done

### Product Increment
The Product Increment is the sum of all the Product Backlog items completed during a Sprint and all the previous ones. Working by increment assures that the team works  towards bringing value to the product at each Sprint. 
A Product Increment must be potentially releasable, if it meets the team's agreed upon "Definition of Done". The latest is a list of conditions that must be met to successfully make a product increment complete.

## __Main Scrum roles__

### Product Owner
The Product Owner (PO) is a key role in every Scrum team. They have the following responsibilities:
* Translating the stakeholders needs into features and user stories that the development team will work with
* managing the product backlog
* ensuring each item is clearly described to the team and prioritize which issues must be worked on first
* adapt the scrum process according to the feedback received from the stakeholders and the development team in order to produce more value

### Scrum Master
The Scrum Master (SM) must ensure a Scrum team is operating as well as possible according to the Scrum values. The Scrum master has the following responsibilities:
*  assure that planning and daily meetings are happening and successful
*  pilot retrospective reviews
*  keep track on the team atmosphere and manage obstacles that can arise while they are working 


### Development Team
The development team is comprised of all the professionals working on completing the tasks in the Scrum Sprint. They can be programmers, designers, writers, data analysts or any other roles needed.
The development team participates in sprint planning by estimating the complexity of their tasks.
They also give some feedback, so the product or the processes can be improved.

## __Scrum Rituals__

### Daily meeting
The entire Scrum team meets for a maximum of 15 minutes. It is a quick way to inform the whole team of the progress and needs of each member. Everyone should give their answers to the following questions:
* What did I do yesterday ?
* What will I work on today ?
* What obstacles do I face ?

It helps everyone to be more accountable and it helps the scrum master to know what help the teams need.

### Sprint Review
At the end of each sprint, the entire team attend a sprint review meeting. All the stakeholders can come at their convenience. This meeting is the occasion to share what has been completed and demonstrate the value and functionalities.
The development team gets useful feedback from the Product Owner and/or the stakeholders. This will be used to adapt the product backlog and be worked on in the following sprints.

### Sprint Retrospective
While the Sprint Review is focused on product development, the Sprint Retrospective is focused on improving the process. The Sprint Retrospective is held after each sprint and happens after the sprint review. 
During this meeting, the SM invite the team members to express the dysfunctions observed during the sprint.

# 2. Management tools

## Git
Git is a decentralized version control system. We are using it on this project for the following reasons:
* every developer knows what the others are working on
* there are no conflicts between functionalities as they are worked on separately
* every developer keeps an up-to-date version of the project, to test and implement their assigned functionalities

## GitHub

We have been using GitHub as a project management tool for the following reasons:
* It is a platform where we can store our shared remote repository. It is accessible to all the team members.
* We use the projects section, where we can create boards. Those boards help us manage our tasks and keep track of what each of the team members are currently working on. 
* We use the wiki section to create and manage the documentation about the MatchMyDev Skills Service.
* We link a commit to the related task issue by starting the commit message by the issue identifier. Exemple : git commit -m "#3 Added a form"