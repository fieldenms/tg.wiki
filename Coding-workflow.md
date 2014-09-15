# Coding workflow

The complexity and the number of current and future features require a more robust approach to managing code versioning. Currently a *central server* model is used where all changes are made to a single **master** branch. In order to better control platform changes to avoid incompatibilities and broken state, a more comprehensive workflow is introduced, which is based on [gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). The referenced tutorial should be used to get familiarised with the *gitflow* workflow. 

This post provides more of a step-by-step instruction on how to apply the *gitflow* to the platform development, listing the relevant git commands for each of the steps.

## Not just the master branch

Instead of coding against the **master** branch, each new feature or even a change to an existing feature should have its own branch. All of such branches should be short-lived copies of the **development** branch that would integrate **all** features and fixes over the development life cycle. The **feature** branches are short-lived simply because they get merged into the **development** branch once corresponding features are completed, and then get deleted in order not to pollute the code tree.

```
master ----------------------->

development -------------------->
```