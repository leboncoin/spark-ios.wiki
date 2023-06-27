# Branching 

Git-Flow is the branching model used in this project.
There are two main branches:
- develop: this is the branch from which all feature branches are branched off. Once the feature is complete, it is merged back to develop.
- main: this is the current released version.

## Steps to Create a Regular Release
1. Start with develop 
`git checkout develop && git pull`
2. Create the release branch
`git checkout -b release`

Create the release using [the release feature in github](https://github.com/adevinta/spark-ios/releases).

## Complete Release
Once the release has completed, the release branch needs to be merged back to main:
1. Once the release is finished, merge the release back to main.
`git checkout release && git pull`
`git checkout master && git pull && git merge release --no-edit`
`git push`

2. Merge main back to develop:
`git checkout develop && git pull && git merge master --no-edit`
`git push`

3. Delete the release branch:
`git branch -d release`
`git push origin --delete release`