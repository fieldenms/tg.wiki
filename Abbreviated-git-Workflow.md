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

> $ **mkdir my-project**

> $ **cd my-project**

> $ **git init**

To create a new repository on a server, for others to clone and/or push to.

> $ **mkdir my-project**

> $ **cd my-project**

> $ **git init --bare**

-----------------------------------------------------------------------------

## Initially obtaining an existing project

1. Identify the project URL, on GitHub visit the main project page and find the "SSH clone URL" to the right of the page.

2. Change to the parent directory e.g. C:\eclipse_workspace or ~/git

3. Issue command:

> $ **git clone <url>**

for example:

> $ **$ git clone git@github.com:fieldenms/t64airways.git**

-----------------------------------------------------------------------------

## Checking the status of your files

To check, which branch you are on, and, which branches are available:

> $ **git branch**

Shows a list of branches available on your local workstation.

> $ **git branch -r**

Shows a list of branches available on the remote server.

> $ **git branch -a**

Shows a list of all branches, local and remote.

-----------------------------------------------------------------------------

