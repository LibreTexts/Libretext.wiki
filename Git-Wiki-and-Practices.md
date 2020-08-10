# What is Git ?
Git is a version control software at the center of all major tech companies. It follows a streamlined, but somewhat nuanced, workflow that allows for Projects to be completed in a simple manner. Although you will encounter Git in all of your programming endeavors, amateur will find the concept and commands to be difficult in the begiiner. This wiki hopes to introduce the concepts of Git and Github, as wells as provide a practical manual for Git commands.

## General Concepts![](https://dzone.com/storage/temp/8813244-git-workflow.png)

### Git operates on a Version Control: **Master-Feature Branching** 
Meaning that there is one [MASTER] branch: this is the live version, with all the code, and (hopefully) no bugs. there are infinite [FEATURE] branches, each pertainint to a specific well you guessed it, feature. These are temporary and only will be merged (absorbed) into the [MASTER] branch, if and when they are bug-free and reviewed.

### Another large concept is **Local vs. Remote**
Any change you do on YOUR computer/repo is a LOCAL change, meaning it has no affect on any master or feature branches on the GitHub (REMOTE) website. once you "push" your changes into a [FEATURE] branch or "merge" it into the [MASTER] branch, then the changes become Remote (away from your Local computer).

### Understanding git commands
Git commands are essential to an effective Git workflow, and allow you to create [FEATURE] branches, pull changes, push changes, merge, commit, add changes, and anything else you can think of. While there will be a glossary of Git commands at the end of this Wiki, I will walk throught the most essential.

## Setting up your workspace A: Github

GitHub is the coder's paradise, the hub of Git. here for Libretexts will be the repository, and the team's branches. It is assumed you know how to navigate this website, or you can ask Henry, Leo, or I, for any help.

## Setting up your workspace B: Software

To write and use Git, there are three (with more) options.
1. Git Bash - https://gitforwindows.org/ - Is a Linux based terminal that provides the quickest way to learn/utilize Git for your project designs
2. Git GUI - https://www.gitforwindows.org/ - Is a Git sponsored GUI, that is a graphical alternative to Git Bash
3. Git Kraken - https://www.gitkraken.com/ - Is a third-party Graphical interface, alternative to Bash and Git GUI. 

To each there own, but Git GUI and Kraken are better for those who prefer a Graphical syntax, while Bash is a quicker (less forgiving) option. Starting off it is best to learn Git Bash and the commands before using a GUI.

## Setting up your workspace C: Pull the Libretexts Repository

This Wiki and Practices will be specific to LibreTexts, but the information is relevant to any project. I will be also showing commands which you can use to follow along. (It is best to start off with Git Bash and learn the commands before using a GUI).
1. Go to desired location - First you must use the cd command to navigate to your desired directory (such as documents/ or desktop/)
   `cd Desktop`
2. Create a folder - It is best to create a folder in which you will clone a repository.
   `mkdir FOLDER-NAME`
3. **Clone the Repo** - You will use your first git command and git clone the repo link
   `git clone https://github.com/LibreTexts/Libretext.git` OR ANY LINK OF A REPO
4. Navigate into Repo - Now you can navigate into your LOCAL Libretexts repository and create [FEATURE] branches, or see the files inside
   `cd REPOSITORY-NAME`
5. Check what's inside - A best practice once you enter your repo is to check the contents to see if anything changes, and to use git status to see any pending actions
   `dir` or on mac `ls`
   `git status`

## Working with Git A: Branching
As I've explaines, [FEATURE] branches are essential to the Git workflow, because they allow changes to be made to the code database WITHOUT altering the live version. Creating a feature branch is simple: (once you are in the repo, see steps above)
   `git checkout -b BRACH-NAME` 
*Checkout is the most common command, and means the user wants to "check" out the branch like a library book (hence the name)
*The `-b` is to tell git you are CREATING and CHECKING OUT a new branch, opposed to simply `git checkout BRANCH-NAME`which is to checkout an already created branch.
    




