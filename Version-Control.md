<div align="center"><img src ="https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/blob/development/ExternalImages/Git.png" width="600" height="250"/></div>

## Introduction 

Git has been used throughout the whole development of the project. It has been used through the Linux terminal and commits have regularly been pushed to GitHub. Follow this link to get to the Git website https://git-scm.com/. The following sections will explain the features of Git that were used and how the project was developed __around__ those features

## Feature Branching

Branches are a common feature of Git but I've been using a specific type of branching during the project. I was first introduced to this when reading up about different Git workflows on the Atlassian website. The workflow that I felt would work best for the project is __Feature Branching__. A link to Atlassian's explanation of Feature branching is here https://www.atlassian.com/git/tutorials/comparing-workflows#feature-branch-workflow.

<div align="center"><img src ="https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/blob/development/ExternalImages/Feature_Branching.png"/></div>
<br>
Featuring branching is about creating a new branch for each feature or in my case I created a new branch for testing different pieces of code. For example, to test the number of permutations a list had I created a new branch called permutations and all relevant code was put into its own file on that branch. This keeps the code tidy and organised. All my feature branches originate from the same branch. In my case, the central branch was called development and all feature branches would end up merged into the development branch. The development branch would eventually be merged into the master branch with all the final working code.
<br>


<div align="center"><img src ="https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/blob/development/ExternalImages/GitCommit.png"/></div>

<div align="center"><img src ="https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/blob/development/ExternalImages/Feature_Branching.png"/></div>


Git Strategy 
- Branching
- Commit Messages