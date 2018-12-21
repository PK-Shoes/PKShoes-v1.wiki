##### Table of Contents  
[1  Overview](#overview)<br/>
[2  Branching](#branching)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[2.1  Feature Branch](#featurebranch)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[2.2  Hotfix Branch](#hotfixbranch)<br/>

<a name="overview"/>

# Overview

Info on [Git](https://git-scm.com/).

<a name="branching"/>

# Branching

We'll be based off of the [Git Flow Worflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) and [Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow).

Repository will have 2 permanent branches:

- **master**
- **develop**

<a name="featurebranch"/>

## Feature Branches

Make a new branch off **develop** if you're working on a new feature. 

Create a pull request to **develop** in GitHub and ask for review when complete. Merge it only after it is approved by other developers. 

Once develop is updated, pull the updated **develop** branch then merge **develop** into **master, and push **master** to origin.

### Example Worflow
```
# Make sure you're on latest version of develop
git checkout develop
git pull origin develop

# Create new branch
git checkout -b new-feature-branch

# Make all commits here and periodically push

# Push all remaining changes before you make your pull request
git push origin new-feature-branch

# Create pull request to develop branch on Github.
# Merge PR and delete branch on Github after approval.

# Pull merged develop branch back down.
git checkout develop
git pull origin develop

# Delete your local branch
git branch -d new-feature-branch

# Now merge develop into master and push back to origin.
git checkout master
git merge develop
git push origin master
```

<a name="hotfixbranch"/>

## Hotfix Branch

Branch [hotfixes](https://en.wikipedia.org/wiki/Hotfix) off of **master** branch. Workflow is similar to feature branch, except that you'll merge back into **master** before merging into **develop**.

After merging pull request to **master**, do the following:

```
git checkout master
git pull origin master
git checkout develop
git merge master
```