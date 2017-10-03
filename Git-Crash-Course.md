## Preface
A good understanding of Git is an incredibly valuable tool for anyone working amongst a group on a single project. At first, learning how to use Git will appear quite complicated and difficult to grasp, but it is actually quite simple and easy to understand. Git is a version control system that allows multiple developers to contribute to a project simultaneously on a project. It is a command-line application with a set of commands to manipulate commits and branches (explained below). This tutorial will help you get started, and in no time you will be a Git Ninja!

## Contents:
- [How Git Works]()
- [Installing Git on your Machine]()
- [Git Setup (Login)]()
- [Cloning the Repository]()
- [Useful Git Commands]()
- [Git Faux Pas]()

## How Git Works
One of Git's biggest advantages is its branching capabilities. This allows someone to branch off of the master branch (where the production-quality code remains) and work on a feature or fix independently of the rest of the project. Once they finish their work, they can merge the branch back into the master branch with the click of a button.
```
FEATURE              o-----o-o---------o-----o
                    /                          \
MASTER    <---o----o------o--o-------------------o------>
```
Feature branches provide an isolated environment for the developer to work. They are also useful for organising different levels of granularity. For instance, in what is known as the Git-Flow, there are three important branches: master, staging, and develop. Master is the parent branch, representing the state of the project that is released to the public (deployed). The staging branch is where pre-release QA is done. Develop is where developers work on the project. All feature branches are branched from develop.
```
FEATURE1              o-----o-o---------o-----o
                    /                          \
DEVELOP   <-------o-----o---o-----------o-------o------>
                         \               \
STAGING   <---------------o---------------o----o-------->
                           \                    \
MASTER    <------------------o-------------------o------>
```
In the diagram above, commits are represented by `o` in the branches. A commit is an individual piece of work. It's a bit like a milestone--when a small piece of the task is completed.

## Installing Git on your Machine
If you're using UNIX, you're in luck! Git come pre-installed on macOS most distributions of Linux. Type `git --version` to check if you have Git installed.

Git does not come pre-installed on Windows (big surprise...), so you will need to install it. [Git Bash](https://git-for-windows.github.io/) is a great option; it emulates a UNIX shell environment so you don't need to use Windows commands. You can also download a version of Git [here](https://git-scm.com/download/win) that you can use in the Command Prompt. There are also graphical Git clients, a quick google search will show a number of them.

## Git Setup (Login)
Let's get you setup to use Git. First, you need to identify yourself. When you first install Git, it's important to set your user name and email address because every commit uses this information. In the terminal:
```
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
```

## Cloning the Repository


## Useful Git Commands

## Git Faux Pas