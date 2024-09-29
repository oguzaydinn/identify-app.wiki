# Git Version Management
First week's first task was about learning Git and Version Management. With Git, developers can take snapshots of their code via commits. These checkpoints allows them to return back to their previous code in a point of failure. Git also allows multiple branches to exist at the same time. This feature is very important when there are multiple teams or people working on the same product, they can keep their side of the development without interruptions from other teams. Here's the main commands and their explanations that I learned while doing my research.

 1. `git init`  
This command initializes git in the directory, creates a hidden .git folder.
 2. `git add`  
Adding files to be tracked is done by this command. Files are added to "staging area". This allows them to be updated in each commit and track their change history. 
 3. `git commit`  
 Commit command creates a snapshot of added files' changes from last commit. Every commit has a unique ID.
 5. `git branch`  
Separate development areas can be created by checkout command. Commits made in a branch doesn't affect other branches. Here's an example diagram about branches on Git.
![git branching example](https://raw.githubusercontent.com/gist/dornfeder/13abff279de357f048e474d4ed6c692d/raw/2dbb70c4b14f3b83170a139649b6ff496f15d05a/example-diagram.svg)
 6. `git checkout`  
 Checkout can be used for directory switching between branches or rewinding back to an old commit.
 8. `git merge`  
Merge is about merging two different branches into one common branch between them.