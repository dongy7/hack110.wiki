# Version Control

Version control is a fundamental aspect of software development in the real world. In this section
I'll give you a brief background on it so that you get a sense of what is going on when you're using
systems like Git.  

Version control keeps track of all changes to a set of files. You can think of it like a Google Drive,
which keeps track of all the files you've added as well as the individual changes in each file. At a high level, version control allows us to save the state of the files in a particular folder and also load the state of any previous version of files that we have saved previously. 

## Git

Git is the most widely used version control system today. Git stores the history of all the changes to a set of files in a place called the *repository*. Unlike other version control systems, every person working on the same repository has a copy of the whole repository. This means that each person can work locally and then sync their changes together at a later point. This is what makes Git so powerful and at the same time tricky to use.

In Git, there is a concept called the *remote*. In order for people to share their work with others, there needs to exist a version of the repository that is hosted on the internet that everyone can reach. This is called a *remote repository* and is usually hosted through services like GitHub.

## Basic Git Actions
I'll go over the actions that you'll be using most frequently when working with Git. 

### Init
*Init* is how we create a new Git repository. It takes the location of the folder in our computer that will
be tracked by Git. This action is done once to start our Git project.

### Add
*Add* is how we add changes to an area called the *staging area*. Unlike Google Drive or Dropbox, we have to tell Git
when to make a snapshot, which is the state of all of our files at a given time. The staging area is where we put the changes that we want to go into the next snapshot.

### Commit
*Commit* is how we create a new snapshot of our repository. It takes all of the changes that we stored in the staging
area and creates a new snapshot based on that. We usually give the command a message that describes what the new changes
in the staging area are about.

### Push
*Push* is how we sync our local snapshots with a remote repository that is on the internet. This allows us to share our
changes with others.

There are many more commands that you can read about [here](https://git-scm.com/book/en/v2). For now these commands should
allow you to work with your GitHub pages repository. 