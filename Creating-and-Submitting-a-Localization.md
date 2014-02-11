NOTE:  The pictures don't seem to be working, nothing I can do about that (it's minalien's website, after all.)

**IMPORTANT**:  PAHIMAR IS NOT ACCEPTING ANY LOCALIZATIONS UNTIL A PUBLIC VERSION IS ABOUT TO BE RELEASED**
## 1. Install Git on your computer.
The first step to creating a localization is to install the Git version control software on your computer. There are a variety of tutorials on installing and using Git around the web - this will vary based on your operating system:
* [GitHub for Windows](http://windows.github.com/) (**Recommended for Windows users unfamiliar with git!**)
* [GitHub for Mac](http://mac.github.com/) (**Recommended for Mac users unfamiliar with git!**)
* [3 Ways to install Git on Linux (Ubuntu)](http://evgeny-goldin.com/blog/3-ways-install-git-linux-ubuntu/)
* [Installing TortoiseGit on Windows](http://uncod.in/blog/installing-tortoisegit-on-windows7/)

## 2. Fork the Equivalent Exchange repository on GitHub
After setting up a GitHub user account, you need to fork the Equivalent Exchange 3 repository. This will allow you to submit pull requests to submit patches (and in our case, localizations) to the main EE3 repository. Do this by navigating to the Equivalent Exchange 3 page and clicking on the Fork button to the right.

![Fork Button](http://minalien.com/wp-content/uploads/tutorialImages/ee3Localization/1-Fork.png)

This will, essentially, copy the Equivalent Exchange 3 repository to your account. All of your edits will be done against this copied repository, and you will have to submit a Pull Request (see below) to submit any modifications to be considered for addition into the main repository.

## 3. Cloning your Repository
Now that you've forked the Equivalent Exchange repository, it's time to clone it. This creates a copy on your computer that you can edit - once you've verified your changes, you can then commit them to your local repository and push them to the server.

Cloning your repository will vary based on how you access git.

### A: GitHub for Windows and Mac
Cloning a repository in GitHub For Windows/Mac is incredibly simple. All you have to do is open the GitHub For Windows/Mac client, log into your account, then click on your name under the *Github* header. This will list all of the repositories associated with your GitHub account (including our forked Equivalent Exchange 3 repository). To clone the repository, simply click on the Equivalent-Exchange-3 repo and click the `Clone` button. This will copy your repository to `My Documents\GitHub\Equivalent-Exchange-3` (different for Mac, of course).

![Cloning your Repository](http://minalien.com/wp-content/uploads/tutorialImages/ee3Localization/3-Clone.png)

### B: Git Command-Line (Windows/Linux/Mac OS X)
To clone your repository through the git command-line, open a command window (Terminal, Command Prompt, whatever your OS calls them) and navigate to a location that you want to store your repository in (note that a folder with the repository name will be created when you clone). Next, we need to get the URL from which you can check out your source code - do this by going to your forked Equivalent-Exchange-3 repository on the GitHub website and copying the text selected (make sure that SSH is the selected button). This will be something along the lines of `git@github.com:Minalien/Equivalent-Exchange-3.git`

![Clone URL](http://minalien.com/wp-content/uploads/tutorialImages/ee3Localization/7-SSH.png)

Next, open a console window (Terminal, Command Prompt, whatever your OS calls them) and navigate to a directory where you want to store repositories (such as `~/GitRepos/`). Then, enter the command `git clone url`, where `url` is the address you copied from your repository. After the clone operation completes, you should have an Equivalent-Exchange-3 folder ready to be modified.

## 4. Create your Localization File
First, browse to your repository (with GitHub For Windows, this will be in My Documents\GitHub\Equivalent-Exchange-3 by default) and go to the `resources\ee3\lang\` folder.

Using any text editor (For Windows, it is recommended that you use [Notepad++](http://notepad-plus-plus.org/)), create your localization. Copy the `en_US.xml` file and rename it based on the locale you wish to translate to (for example, Japanese would be `ja_JP.xml`). If you don't know your locale, you can get a list from [Oracle's website](http://www.oracle.com/technetwork/java/javase/locales-137662.html).

**IMPORTANT:** Make sure that when you save the file, your localization file is saved with _UTF-8_ encoding, _with_ `BOM` support. In Notepad++, you can do this by going to the Encoding menu and selecting UTF-8.

![Encoding in Notepad++](http://minalien.com/wp-content/uploads/tutorialImages/ee3Localization/2-Encoding.png)

## 5. Adding your file to the Git repository
Now that your file is created, we have to tell the git repository that we want to track any changes made to it. The way you do this will vary based on how you're using Git.

### A: GitHub for Windows
Open the Equivalent-Exchange-3 repository under **local** in GitHub for Windows, and you should see a note that says Uncommitted Changes. Click on the Show button, which will show the changes that need to be saved on the left-hand side as well as a message to be attached with the commit (say something like "Adding <language> localization."). Click on the Commit button to save your changes to the repository.

![Committing your files](http://minalien.com/wp-content/uploads/tutorialImages/ee3Localization/4-Commit.png)

### B: Git Command-Line (Windows/Linux/Mac OS X)
Unlike the process for using GitHub for Windows, there are two steps to adding and committing a file through the git command line. First, we must add the file to the git repository, and then we must actually commit it. Open a console window and navigate to the Equivalent-Exchange-3 repository (e.g. `~/GitRepos/Equivalent-Exchange-3`). There are two ways to add files through the git command line: the first, which we will not be doing, is to add each file individually, the second is to add all changed files at once.

To add all untracked files to the repository, you use the following command from the `Equivalent-Exchange-3` directory: `git add .` (note the period - it is required). This will add all files in this directory and all sub-directories that are not already tracked.

The second step is to actually commit the changes. When we do this, we must specify a message - something that acts as a "note" for what changes we have made. Committing is just as easy as adding files: `git commit -am "Your commit message here"`. The `a` flag means we want to commit all changes made, and the `m` flag declares that we are specifying a message for the commit. Keep your console window open for the next step.

## 6.　Pushing your changes to GitHub
Now that you've written your translation, it's time to push your changes to GitHub. Again, this will vary based on your Git client.

### A: GitHub for Windows
This is the simplest step of all for GitHub For Windows users - simply click the sync button, and your changes will be pushed to GitHub.

![Syncing your changes](http://minalien.com/wp-content/uploads/tutorialImages/ee3Localization/5-Sync.png)

### B: Git Command-Line (Windows/Linux/OS X)
We're now on to our final step, and it is (unsurprisingly) just as easy as the last. Here, we are going to take our local repository and push (upload) the changes to GitHub. The command is simple, `git push remote origin`. In this, `remote` is the name of the GitHub address (which was automatically set by GitHub before you cloned), and `origin` is the name of the branch you want to push (branching is a more advanced Git term, and I wouldn't worry about it if you're doing nothing more complex than translations - just know that for this you need to use master).

## 7. Submitting a Pull request
Now that you've submitted your repository to GitHub, it's time to submit a pull request. This will tell the main EE3 repository that you've made some changes that need to be included in the main repository. Go to your repository on GitHub (in your web browser, not your client) - all you have to do is click the Pull Request button, and wait for pahimar to approve the changes. If you've made any mistakes and need to fix them, all you have to do is re-sync (or push) your changes before the pull request is approved. If your pull request was already approved, simply issue a new one after pushing the changes to GitHub.

![Pull Request](http://minalien.com/wp-content/uploads/tutorialImages/ee3Localization/6-Pull.png)