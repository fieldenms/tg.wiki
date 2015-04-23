### A quick reference for several commands

## Contents

1. [Abstract](#abstract)
2. [Initially configuring a git workstation](#initially-configuring-a-git-workstation)
3. [Creating a new project](#creating-a-new-project)
4. [Initially obtaining an existing project](#initially-obtaining-an-existing-project)
5. [Checking the status of your files](#checking-the-status-of-your-files)
   1. [Checking the selected branch](#checking-the-selected-branch)
   2. [Checking for uncommitted changes](#checking-for-uncommitted-changes)
6. [Committing changes](#committing-changes)
7. [TODO](#todo)

-----------------------------------------------------------------------------

## Abstract

This document provides a quick reference guide for several potentially useful git commands.

-----------------------------------------------------------------------------

## Initially configuring a git workstation

1. Define the name you want attached to your commit transactions:

```
$ git config --global user.name "<name>"
```

2. Define the email you want attached to your commit transactions:

```
$ git config --global user.email "<email address>"
```

3. Enables helpful colorization of command line output:

```
$ git config --global color.ui auto
```

4. Define the conflict resolution utility (kdiff3 has been recommended, and should be installed first):

```
$ git config --global merge.tool kdiff3

```

_Note that the points in this section are actually numbered 1, 2, 3, 4, but GitHub insists on rendering them as 1, 1, 1, 1._

-----------------------------------------------------------------------------

## Creating a new project

To create a new local repository for local commits only:

```
$ mkdir my-project
$ cd my-project
$ git init
```

To create a new repository on a server, for others to clone and/or push to (note the .git extension to the directory name, used as a convention):

```
$ mkdir my-project.git
$ cd my-project.git
$ git init --bare
```

-----------------------------------------------------------------------------

## Initially obtaining an existing project

1. Identify the project URL, for example on GitHub visit the main project page and find the "SSH clone URL" to the right of the page.

2. Change to the parent directory e.g. C:\eclipse_workspace or ~/git

3. Issue command:

```
$ git clone <url>
```

for example:

```
$ git clone git@github.com:fieldenms/t64airways.git
```

-----------------------------------------------------------------------------

## Checking the status of your local files

### Checking the selected branch

To check, which branch you are on, and, which branches are available locally:

```
C:\eclipse_workspace\t64airways [develop]> git branch
```

For example (noting that the branch with the asterisk is the currently selected branch):

```
C:\eclipse_workspace\t64airways [develop]> git branch
* develop
```

To check, which branches are available on the remote server:

```
C:\eclipse_workspace\t64airways [develop]> git branch -r
```

For example (no branch has an asterisk because this is only a list of remote branches):

```
C:\eclipse_workspace\t64airways [develop]> git branch -r
  origin/HEAD -> origin/develop
  origin/Incident-16060
  origin/PoLineAuthorisation
  origin/develop
  origin/master
```

To show a list of all branches, local and remote:

```
C:\eclipse_workspace\t64airways [develop]> git branch -a
```

For example (noting that the branch with the asterisk is the currently selected branch):

```
C:\eclipse_workspace\t64airways [develop]> git branch -a
* develop
  remotes/origin/HEAD -> origin/develop
  remotes/origin/Incident-16060
  remotes/origin/PoLineAuthorisation
  remotes/origin/develop
  remotes/origin/master
```

### Checking for uncommitted changes:

To check for uncommitted changes:

```
C:\eclipse_workspace\t64airways [develop]> git status
```

For example (showing that there are no uncommitted changes):

```
C:\eclipse_workspace\t64airways [develop]> git status
On branch develop
Your branch is up-to-date with 'origin/develop'.

nothing to commit, working directory clean
```

For example (showing that there are some uncommitted changes (new and edited files)):

```
C:\eclipse_workspace\t64airways [develop +1 ~1 -0 !]> git status
On branch develop
Your branch is up-to-date with 'origin/develop'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   readme.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        new_file.txt

no changes added to commit (use "git add" and/or "git commit -a")
```

-----------------------------------------------------------------------------

## Committing changes

1. Check for changes to commit (see above).

2. Group files into logical groups for separate commit (e.g. SQL scripts in one commit, work order forms in another commit).

3. Select files from one logical group for comitting (repeat for each file to commit):

```
$ git add <file>
```

For example:

```
$ git add readme.txt
```

4. Commit the file/s:

```
$ git commit -m "<commit message>"
```

For example:

```
$ git commit -m "Enhanced the line-up to consist simply of six hydrocoptic marzel vanes so fitted to the ambifacient lunar wane shaft that side-fumbling was effectively prevented."
```

5. Repeat steps 3 and 4 for each of the remaining logical groups.

6. Alternatively, commit all changes as one big commit (less recommended):

```
$ git add .
$ git commit -m "<commit message>"
```

-----------------------------------------------------------------------------

## TODO

- [ ] Nothing.

