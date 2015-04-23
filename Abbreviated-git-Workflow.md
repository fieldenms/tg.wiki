### A quick reference for several commands

## Contents

1. [Abstract](#abstract)
2. [Creating a new project](#creating-a-new-project)
3. [Initially obtaining an existing project](#initially-obtaining-an-existing-project)
4. [Checking the status of your files](#checking-the-status-of-your-files)

-----------------------------------------------------------------------------

## Abstract

This document provides a quick reference guide for several potentially useful git commands.

-----------------------------------------------------------------------------

## Creating a new project

To create a new local repository for local commits only:

```
$ **mkdir my-project**
$ **cd my-project**
$ **git init**
```

To create a new repository on a server, for others to clone and/or push to (note the .git extension to the directory name, used as a convention):

```
> $ **mkdir my-project.git**

> $ **cd my-project.git**

> $ **git init --bare**
```

-----------------------------------------------------------------------------

## Initially obtaining an existing project

1. Identify the project URL, on GitHub visit the main project page and find the "SSH clone URL" to the right of the page.

2. Change to the parent directory e.g. C:\eclipse_workspace or ~/git

3. Issue command:

> $ **git clone <url>**

for example:

> $ **git clone git@github.com:fieldenms/t64airways.git**

-----------------------------------------------------------------------------

## Checking the status of your local files

### Checking the selected branch

To check, which branch you are on, and, which branches are available locally:

> $ **git branch**

For example (noting that the branch with the asterisk is the currently selected branch):

```
> C:\eclipse_workspace\t64airways [develop]> **git branch**
> * develop
```

To check, which branches are available on the remote server:

> $ **git branch -r**

For example (no branch has an asterisk because this is only a list of remote branches):

> C:\eclipse_workspace\t64airways [develop]> **git branch -r**
>   origin/HEAD -> origin/develop
>   origin/Incident-16060
>   origin/PoLineAuthorisation
>   origin/develop
>   origin/master

To show a list of all branches, local and remote:

> $ **git branch -a**

For example (noting that the branch with the asterisk is the currently selected branch):

> C:\eclipse_workspace\t64airways [develop]> git branch -a
> * develop
>   remotes/origin/HEAD -> origin/develop
>   remotes/origin/Incident-16060
>   remotes/origin/PoLineAuthorisation
>   remotes/origin/develop
>   remotes/origin/master

-----------------------------------------------------------------------------

