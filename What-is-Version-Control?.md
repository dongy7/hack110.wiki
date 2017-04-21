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