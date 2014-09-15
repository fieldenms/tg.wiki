# Coding workflow

The complexity and the number of current and future features require a more robust approach to managing code versioning. Currently a *central server* model is used where all changes are made to a single **master** branch. In order to better control platform changes to avoid incompatibilities and broken state, a more comprehensive workflow is introduced, which is based on [gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). The referenced tutorial should be used to get familiarised with the *gitflow* workflow. 

This post provides more of a step-by-step instruction on how to apply the *gitflow* to the platform development, listing the relevant git commands for each of the steps.

## Not just the master branch

Instead of coding against the **master** branch, each new feature or even a change to an existing feature should have its own branch. All of such branches should be short-lived copies of the **develop** branch that would integrate **all** features and fixes over the development life cycle. The **feature** branches are short-lived simply because they get merged into the **develop** branch once corresponding features are completed, and then get deleted in order not to pollute the code tree.

There are some other branches, which will be introduced in this post as we've need them.

## From master to develop

Originally any repository has only a single branch -- the **master** branch. The same is true for TG repo, and all existing changes to the platform as of this writing are present on the **master** branch.

Once the *gitflow* workflow is adopted, there should be no direct commits to the **master** branch. Instead, it would only receive new commits by getting merged with either some **hotfix** or **release-x.x** branches.

Branch **develop** gets created as a copy of branch **master** and is used to accumulate all future changes. But, this also does not happen by committing changes to **develop** directly. 

Thus far, we know that branch **develop** is a copy of **master**, which is illustrated in ASCII art below.

```
master ----------------------->
            \
develop -------------------->
```

## Need a feature?

Before starting the development of any new feature and assuming that the TG project is already cloned, one should make the **develop** branch to be the tracking branch for development (i.e. the current one) by executing the following command:

```
git pull
git checkout -b develop origin/develop
```