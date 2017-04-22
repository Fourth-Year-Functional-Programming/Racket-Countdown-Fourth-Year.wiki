<div align="center"><img src ="https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/blob/development/ExternalImages/Git.png" width="600" height="250"/></div>

## Introduction 

Git has been used throughout the whole development of the project. It has been used through the __Linux Terminal__ and commits have regularly been pushed to GitHub. Follow this link to get to the Git website https://git-scm.com/. The following sections will explain the features of Git that were used and how the project was developed __around__ those features

## Feature Branching

Branches are a common feature of Git but I've been using a specific type of branching during the project. I was first introduced to this when reading up about different Git workflows on the Atlassian website. The workflow that I felt would work best for the project is __Feature Branching__. A link to Atlassian's explanation of Feature branching is here https://www.atlassian.com/git/tutorials/comparing-workflows#feature-branch-workflow.

<div align="center"><img src ="https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/blob/development/ExternalImages/Feature_Branching.png"/></div>
<br>
Featuring branching is about creating a new branch for each feature or in my case I created a new branch for testing different pieces of code. For example, to test the number of permutations a list had I created a new branch called permutations and all relevant code was put into its own file on that branch. This keeps the code tidy and organised. All my feature branches originate from the same branch. In my case, the central branch was called development and all feature branches would end up merged into the development branch. The development branch would eventually be merged into the master branch with all the final working code.
<br>

## Better Commit Messages

Throughout development, there is always a lot of commits made, this is the foundation of Git and version control in general. Sometimes it's required to go back to previous commits and see what changes were made. This should be an easy task but often the commit messages left are poor and can leave no detail as to what was actually committed. That's why after reading this blog post https://chris.beams.io/posts/git-commit/?__s=rtnospeeispyxyhept93 I decided to take the advice and write better commit messages.

Commit messages are now given a __title__, usually a verb and it's indicated by using a capital letter for the title. The rest of the message is treated as the description of what was done. To keep this information more focused and easy to read, message lengths are kept to around 50 characters or less. I believe by making these changes to commit messages, Git workflow can be made easier for everyone involved with the development of the project. An example of how clean and easy to read this style of commit messages can be seen below.

<br>
<div align="center"><img src ="https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/blob/development/ExternalImages/GitCommit.png"/></div>
