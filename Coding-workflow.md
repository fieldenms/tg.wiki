# Coding workflow

The complexity and the number of current and future features require a more robust approach to managing code versioning. Currently a *central server* model is used where all changes are made to a single ```master``` branch. In order to better control platform changes to avoid incompatibilities and broken state, a more comprehensive workflow is introduced, which is based on [gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). The referenced tutorial should be used to get familiarised with the *gitflow* workflow. 

This post provides more of a step-by-step instruction on how to apply the *gitflow* to the platform development, listing the relevant git commands for each of the steps.

## Not just the master branch

Instead of coding against the ```master``` branch, each new feature or even a change to an existing feature should have its own branch. All of such branches should be short-lived copies of the ```develop``` branch that would integrate ```all``` features and fixes over the development life cycle. The ```feature``` branches are short-lived simply because they get merged into the ```develop``` branch once corresponding features are completed, and then get deleted in order not to pollute the code tree.

There are some other branches, which will be introduced in this post as we've need them.

## From master to develop

Originally any repository has only a single branch -- the ```master``` branch. The same is true for TG repo, and all existing changes to the platform as of this writing are present on the ```master``` branch.

Once the *gitflow* workflow is adopted, there should be no direct commits to the ```master``` branch. Instead, it would only receive new commits by getting merged with either some ```hotfix``` or ```release-x.x``` branches.

Branch ```develop``` gets created as a copy of branch ```master``` and is used to accumulate all future changes. But, this also does not happen by committing changes to ```develop``` directly. 

Thus far, we know that branch ```develop``` is a copy of ```master```, which is illustrated in ASCII art below.

```
master ---------------->
       \
develop -------------------->
```

## Need a feature?

Before starting the development of any new feature and assuming that the TG project is already cloned, one should make the ```develop``` branch to be the tracking branch for development (i.e. the current one) by executing the following commands:

```
git pull
git checkout -b develop origin/develop
```

Next, it is needed to create a new ```feature``` branch that would accumulate all relevant changes for a specific feature. It is important to understand that a ```feature``` branch should exist no only locally, but shared with other developer by pushing it to the central repository. This makes it possible for several developers to work on the same feature. Also, there should be as many ```feature``` branches as necessary at the same time. These branches should be named uniquely, of course. It is strongly suggested that each feature be specified in a separate issue (could be an umbrella issue for smaller tasks), and thus a corresponding branch should be named ```Issue-#?```.

For example, the following command creates a new ```feature``` branch to cover changes for issue #30:
```
git checkout -b Issue-#30 develop
```

The token *develop* at the end of the command indicates that a newly created branch is branched out from branch ```develop```, but this is still a local branch. The following command should be used in order to push it to a central repository:

```
git push -u origin Issue-#30
```

After the above changes, the code tree would look something like the ASCII art below:

```
master ----------->
       \
develop ---------->
           \
        Issue-#30 -->
```

It is very important that branch ...
