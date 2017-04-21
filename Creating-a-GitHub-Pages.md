## Introduction
In this tutorial, I'll be walking you through how to create you own GitHub Pages that you will use to introduce your Hackathon project! If you're interested in the basic idea behind Git and version control, check out this [page](https://github.com/dongy7/hack110/wiki/What-is-Version-Control%3F).

##### Table of Contents
- [Setup](#setup)
  - [GitHub](#gitHub)
  - [GitKraken](#gitkraken)
  - [Atom](#atom)
- [Building a GitHub Pages](#building-a-github-pages)
  - [Creating a Web Page](#creating-a-web-page)
  - [Making our first commit](#making-our-first-commit)
    - [Staging Changes](#staging-changes)
    - [Committing](#committing)
    - [Pushing to GitHub](#pushing-to-github)

## Setup

### GitHub

First head over to [GitHub](https://github.com/) and sign up for an account. 

### GitKraken

#### Installation
We'll be using a program called GitKraken to use the Git version control system. It has a clean and user-friendly interface that makes Git very simple to use. Follow the [instructions](https://support.gitkraken.com/how-to-install) to download and install GitKraken.

#### Setting up a Profile
We'll first set up our user profile. Git will use this information to identify the changes that we make to our files. First click on the stacked icon on the upper right and select **Preferences**.

[[https://github.com/dongy7/hack110/blob/master/img/pref.PNG]]

Next, go to **Profiles** and then click on **Add A Profile**. Enter your name and the email address that you used to sign up with GitHub.

[[https://github.com/dongy7/hack110/blob/master/img/profile.PNG]]

#### Connecting to GitHub
Next, we'll connect our GitHub account so that we can sync our local project with GitHub.
In **Preferences**, select the **Authentication** tab. Click the **Connect to GitHub** button and it will
a web browser where you'll need to login in to allow GitKraken access to our GitHub account.

[[https://github.com/dongy7/hack110/blob/master/img/auth.png]]

When you're done, exit the preferences menu by click on **Exit Preferences** at the top left.

### Creating our repository
Now that we have setup Git and GitHub, we'll create a new repository that will contain our web page.
Click the file icon on the top left and then go to **Init** then **GitHub.com**. Select your GitHub
account and name the repository as **\<username\>.github.io**, replacing *\<username\>* with your GitHub username.

Then, create a new folder called **\<username\>.github.io** in your computer by click on **Browse** replacing *\<username\>* with your GitHub username. Select the folder
that you just created. When you're done click **Create Repository and Clone**. This will create the repository
on our local computer as well as on GitHub.

[[https://github.com/dongy7/hack110/blob/master/img/init.PNG]]

### Atom
To create our web page, we'll need to use a text editor. The one I'll be showing you is [Atom](https://atom.io/).
It has a lot of great plugins that are useful for web development. Download and install Atom to your computer.

## Building a Github Pages

### Creating a Web Page
Now that we have our profile set up, we'll be creating the repository that will contain our web page. The way web pages are represented is through a language called [HTML](https://developer.mozilla.org/en-US/docs/Web/HTML). It tells the web browser the structure of our web page and the various contents contained like text and images. 

Open up Atom and open the directory that you used to create your repository by going to **File** then **Open Folder** and then selecting the repository location.

Next, create a new file by right clicking on the project name on the left sidebar and selecting **New File**.
Name the file **index.html**.

[[https://github.com/dongy7/hack110/blob/master/img/newfile.png]]

[[https://github.com/dongy7/hack110/blob/master/img/index.PNG]]

Add the following content into the new file that we created:
```html
<!DOCTYPE html>
<html>
<body>
<h1>Hello World</h1>
<p>I'm hosted with GitHub Pages.</p>
</body>
</html>
```
This is a basic HTML describing a page with a title and a paragraph.

Save the file by going to **File** then **Save**.

### Making our first commit
Head back to GitKraken. You should notice that we have an unstaged file. You can think
of the staging area as like a loading dock where we place the changes to the files that
we want to ship. If you click on the file name, you'll see the html page that we created
in the previous part highlighted in green. The green means that these lines were added from the
previous version. If you deleted a line, then you'll see that line highlighted in red. 

#### Staging Changes
Let's go ahead and stage the html file we created. Go ahead and press **stage all changes** button on the top right corner. You can see our file is now staged. 

[[https://github.com/dongy7/hack110/blob/master/img/staged.PNG]]

### Committing

Next, we'll commit the staged files. You can think of this step as 
like shipping the staged changes in our loading dock. To commit, we need to provide a brief description of what
the change is about. Writing a good commit message is an [art](https://chris.beams.io/posts/git-commit/) in itself, but we'll just stick to the basics. Once you have the message written in the commit message box, press **commit**.

[[https://github.com/dongy7/hack110/blob/master/img/commit.PNG]]

Congratulations, you have made your first Git commit! If you look at the center box, you'll see that our new commit is showing up at the very top. 

[[https://github.com/dongy7/hack110/blob/master/img/push.PNG]]

Git keeps track of all the history of changes that we make to our files. As you keep adding
commits, the visual history and the commit messages will give you a good overview of the progress you've made. Remember
to commit often!

### Pushing to GitHub
So far we've been working with our local repository on our computer. To share our changes with the world,
we need to *push* the commits that we've made to a remote repository that is on the internet. Thankfully,
GitKraken has already created the repository for us on GitHub. All we need to do now is push our changes.
Simply click the **Push** button on the top menu. Your changes should now be synced with the GitHub remote repository.

Navigate to **\<username\>.github.io** in your web browser, replacing *\<username\>* with your GitHub username.
You should see the following page. 

[[https://github.com/dongy7/hack110/blob/master/img/hello.PNG]]

Congratulations, you have created your own GitHub pages! Currently
our page looks very empty and simple. In our next workshop, we'll be showing you how to customize this page
with HTML and CSS.