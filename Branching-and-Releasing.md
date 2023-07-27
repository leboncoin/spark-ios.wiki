# Branching 

The master branch is `main`. This branch should always build and be deployable at any time.

When starting a new component or feature, create a new branch for that component using the naming convention: `feature\[Component Name]`.

To avoid having very large PR's, single tasks of building a new component should be branched from this feature branch and the PR made against this feature branch. 

The separate task branches of a feature need not be complete, but should compile and build. The task branches should have a similar name to the feature branch: `feature\[Component Name]\[Task name]`.

When the feature is complete, i.e. all the tasks are completed and the PRs have been merged back to the main feature branch, a PR of the feature branch should be created against `main`. 

## Steps to Create a Regular Release
1. Start with main

    ```shell
    git checkout main && git pull
    ```

2. Create the release using [the release feature in github](https://github.com/adevinta/spark-ios/releases).
> 1. Click on **Draft a new release**
> 2. Click on **Choose a tag** a create a new tag*** X.Y.Z
> 3. Click on **Generate release note** 
> 4. Check only on **Set as the latest release** case and uncheck the others
> 5. Final step, click on **Publish release**


## Steps to Create a Hotfix Release

1. To create a hotfix, create a branch from the latest release tag:

   ```shell
   git checkout -b hotfix [Tag]  
   ```

2. Create a sub-branch from the `hotfix` branch, 

  ```shell
  git checkout hotfix && git pull
  git checkout -b hotfix/[Hotfix name]
  ```

3. Create a PR from the branch that fixes the issue against the `hotfix` branch.

4. Once the PR is merged, create the release from the hotfix branch. See [the release feature in github](https://github.com/adevinta/spark-ios/releases)

5. When the hotfix release has been created, create a PR from the `hotfix` branch against `main` to integrate the hotfix back to `main`