<div align="center"><img src ="https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/blob/development/ExternalImages/ProjectManagement.png"/></div>

## Introduction 

To manage this project external software to GitHub was used. This software called __Zube.io__ manages projects much like GitHubs own __Projects__ and __Issues__. However, Zube.io has more features and is more professional compared to what is provided on GitHub. Special attention was also given to __repository management__ which aided in the overall project management and will be discussed below.

## Zube Benefits

Zube allows you to create _issues_ within its own interface and these will be connected to your GitHub. The benefit of using Zube here is that you can do more with your issues. They can be assigned to different boards such as __Kanban__ and __Sprint__ Boards, they can be assigned __tickets__ for extra tracking and they can be assigned to milestones. 

Zube provides lots of other features as well such as __Epics__ for grouping issues together, an issue manager interface to finding all information about all issues and the ability to add and create your own labels for issues. 

The user interface with Zube is also much better than what you get with GitHubs project management tools. 

## Management 

For this project, I used issues and the Kanban board to plan out what needed to be done. When it was decided what needed to be added to the project an issue was created. Often there were many issues at any one time and these were treated as a TODO list. It added much-needed focus to the project and stopped me going off on a tangent when developing. The use of the Kanban board added to this as you can categorise where your issues are while working on them E.G Ready, In Progress, Finished. Below is a screenshot of the Zube UI and my Kanban board.

<div align="center"><img src ="https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/blob/development/ExternalImages/ZubeUI.png"/></div>

## Repository Management

As I have two repositories related to the project I decided to create an __Organisation__, that way they are connected under the same name. One repository is the __Test__ repo and the other is the __Countdown Project__ repo. By going to the Organisation you can see both repositories and this is much easier than going to the profile page to find two separate repositories.

<div align="center"><img src ="https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/blob/development/ExternalImages/RepoManagement.png"/></div>

## Branch Management

As I was using the Feature Branching workflow it was inevitable that my repository would end up having a __lot of branches__. To deal with these I created a naming strategy for branches to make them easy to find and easy to know what their purpose was. 

The naming of the branches use the following format

**Initials**-**Description**-**Date**

* Initials - These are the initials of the person who created the branch
* Description - This is information about what the branch is for
* Date - This is the date the branch was created. The date also has a special format which is           
          **Year**-**Month**-**Day**. This order is chosen as the number which changes least goes first 
          and the number which changes most goes last.

Below is an example of what the branching looks like. The feature branches are branched from Development branch and use the naming format explained above. I feel this leads to better repository management overall and can aid development.

```
Master---->Test---->Development
                         |
                         |----> cm-permutations-17.04.18
```
Example of clean and tidy branch names

<div align="center"><img src ="https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/blob/development/ExternalImages/BranchNames.png"/></div>