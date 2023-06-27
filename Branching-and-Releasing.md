# Branching 

Git-Flow is the branching model used in this project.
There are two main branches:
- develop: this is the branch from which all feature branches are branched off. Once the feature is complete, it is merged back to develop.
- main: this is the current released version.

## Steps to Create a Regular Release
1. Start with develop 

    ```shell
    git checkout develop && git pull
    ```

2. Create the release branch

    ```shell
    git checkout -b release
    git push --set-upstream origin release
    ```

Create the release using [the release feature in github](https://github.com/adevinta/spark-ios/releases).

## Standard Release
Once the release has completed, the release branch needs to be merged back to main:

1. Once the release is finished, merge the release back to main.

    ```shell
    git checkout release && git pull
    git checkout main && git pull && git merge release --no-edit
    git push
    ```

2. Merge main back to develop:

    ```shell
    git checkout develop && git pull && git merge main --no-edit
    git push
    ```

3. Delete the release branch:

    ```shell
    git branch -d release`
    git push origin --delete release`
    ```

## Hotfix Release
In case of a hotfix: 

1. Start with the main branch

  ```shell
  git checkout main && git pull
  ```

2. Create a release branch:

  ```shell
  git checkout -b release
  git push --set-upstream origin release
  ```

3. Create a hotfix branch merging from release:

  ```shell
  git checkout release && git pull
  git checkout -b hotfix/xxxx
  ```

4. Create a pull request of the hotfix branch agains release.

5. Create the release as described above. 

6. Merge release back to main, and main back to develop, as described above.
