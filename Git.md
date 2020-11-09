WIP...

# Contents

1. [**Overview**](#overview)

    1. [Git Terminology](#git-terminology)

2. [**Basic Commands**](#basic-commands)

    1. [Clone](#git-clone)

    2. [Checkout](#git-checkout)

    3. [Branch](#git-branch)

    4. [Pull](#git-pull)

    5. [Add](#git-add)

    6. [Commit](#git-commit)

    7. [Push](#git-push)

    8. [Merge](#git-merge)

3. [**Useful Commands**](#useful-commands)

    1. [Status](#git-status)

    2. [Stash](#git-stash)

    3. [Log](#git-log)

    4. [Revert](#git-revert)

    5. [Reset](#git-reset)

3. [**.gitignore**](#gitignore)

4. [**README.MD**](#readme)

5. [**LICENSE**](#license)

# **Overview**

Git is awesome!

But why do we want to use it? There are a few reasons.

1. It makes it way easier to collaborate with colleagues on a shared codebase.
2. It provides easy tracking for what exactly has been changed in the code.
3. We can easily go back to a different version of the code if/when the current version of the code does not work.

Those are a few reasons, but there are many more.

## Git terminology

1. Master branch: The branch that stores the current version of the code.
2. GUI: Graphical User Interface. (A website is almost always a GUI)

# **Basic Commands**

## git clone

This is the first thing that you're going to want to do before you start working on a git project. This allows you to make a copy of the source code that is stored in the cloud on your local machine. The syntax for this (in the terminal) is:

```git clone <git repo URL>```

The git repo URL can easily be found on GitHub on the project's homepage.

## git checkout

This may be a the second option that you need to perform before you start working on the code. That will depend on the project structure. This command allows you to change the code on your local machine to another *branch*. A branch is another version of the source code which is stored in the same repository. Branches are mainly used for development to avoid affecting the main version of the source code when you are working on the codebase.

```git checkout <branch-name>```

The list of branch names can be found on the homepage of the GitHub repo.

## git branch

If there is no existing branch for you to checkout or if you want to create a new branch for a story, you have to use the branch command:

```git branch <branch-name>```

This will create a branch from the currently checked-out branch with the branch name specified. After this, you will need to checkout the new branch to begin working on it.

You may also want to delete a branch once you are done with it. After it is merged, you can run the command:

```git branch -d <branch-name>```

and that will delete the branch on your local machine. Also, using GitHub's GUI, a branch can be deleted after it is successfully merged.

## git pull

Pulling the newest version of the source code to your local machine is something that you will want to do often. This will synchronize any changes that have been made on the GitHub server to your machine so you are working with the newest code. Note: this will only work on the current branch and you will have to perform a pull for every branch you want the latest changes on.

```git pull```

## git add

Adding your code to the current commit is something that needs to be done once you have finished making additions or changes to the code.

```git add <filename>```

The ```<filename>``` parameter will need to be the filename from the perspective of the project folder. i.e. if there is a subfolder in which a file is stored, you will have to include the subfolder in the name when you add the file. Otherwise, you can use the ```*``` symbol to add every change that has been made to the current commit.

## git commit

Committing your code is the second step in the process of getting new code onto the git server. When you make a commit, you are committing to your local machine and those changes are not made to the server yet.

```git commit -m "commit message"```

It is required for a commit message to be added in the commit. This can either be included directly in the command line, or will be required after the commit is made in the default editor. Either way, the commit message will be required. A commit message is a short message describing the changes that were made to the code.

## git push

Pushing is the final step in adding changes to the server (But not the final step in the process!). Once all relevant commits are made, use this command to push your changes to the git server. You will probably need to enter your GitHub credentials so the commits can be authorized.

```git push```

## git merge

A merge is taking a branch and merging it's development history of the two branches. In other words, this will take the latest changes of both branches and include them into the destination branch. The easiest way to merge your development branch to the master branch is to do it through the GitHub GUI. For some projects it may be required to do it through the GUI as it contains options for reviews and finishing stories within ZenHub. But in case you do not need to merge through these methods, you can merge the currently checked out branch to any other branch by calling:

```git merge <branch-name to merge to>```

There are a number of complications that can happen when you are attempting to merge two branches. This will not cover all problems, but a possible solution is below.

```
git checkout master
git pull
git checkout <dev-branch>
git merge master
git checkout master
git merge <dev-branch>
```

By following those steps, you may be able to prevent problems if the master branch had changed after the development branch was created from master. This will synchronize changes and push your latest changes to the master branch. The same steps can be performed through the GitHub GUI.

# Useful Commands

## git status

This command is useful in case you've forgotten what has been added (or removed) from the current commit. Calling ```git status``` will show you what is currently staged for the commit, if anything has been removed, or if there are any merge conflicts that need to be resolved.

```git status```

## git stash

The stash command allows you to save any work or changes that have been made to the currently checked out branch. This will allow you to save your work in case you need to checkout a different branch since git will not allow you to switch branches if your local branch has any un-committed changes.

```git stash```

To re-apply the latest stash, simply run:

```git stash apply```

If you want to apply a different stash other than the latest, run:

```git stash list```

And lastly, to apply the stash:

```git stash apply <stash number>```

## git log

The log command will display all commits made to the current branch with the commit message, time and commit hash code. This is useful when you want to revert your codebase to a certain commit, or if you want to check a commit hash, or if you need to check whether there will be merge conflicts.

```git log```

## git revert

The revert command is useful in case you make a commit that you would like to undo. You can also go back any number of commit if you specify the correct commit hash. Use the git log command to find the commit hash, copy it and run the following:

```git revert <commit hash>```

It is important to know that even though reverting will take the code base back in time, the commits that you 'undid' will still show in the commit history. The revert command merely takes the code from the commit hash that you specified and re-commits it. This undoes the changes in the commits between, but does not erase the history. You will also need to perform ```git push``` to synchronize your changes with the git server.

## git reset

The reset command is like a last resort for git. If you have made many changes to your local repository and you would like to undo those changes, you can run the reset command to bring your commit history back to the same commit on the git server.

```git reset```

There are three types of resets.

1. --soft
    This will reset the commit HEAD (i.e. the current commit) to the same as the git server. All of the changes that are made before the reset are kept and seen as staged changes.
2. --mixed
    This will reset the commit HEAD to the same as the server and will keep the changes that were made before the reset, but those changes will appear as unstaged changes.
3. --hard
    This will do the same reset to the HEAD as the other two options, but will discard any changes made to the code.

# .gitignore

The gitignore is a very useful file when dealing with projects that, when compiled, can leave lots of 'junk'. This is the same with some IDEs and various other libraries and such. The gitignore can specify any file that matches a certain criteria to not be added to any commit unless specifically asked to. This is very useful when paired with ```git add *``` as sometimes this command can add unwanted changes or new files to the current commit. There are a few rules when writing a .gitignore file.

1. You may specify a complete filename and path.
    This is done by directly including the filename in the .gitignore file. E.g.

    ```filename.txt``` **or** (to represent a specific file)

    ```*.txt``` **or** (to represent any file with the extension .txt)

    ```filename.*``` **or** (to represent any file who's name is filename, but has any extension)

    ```foldername/filename.txt``` (to represent a file within a folder)

2. You may specify folders
    This is done by including the name of the folder along with any slashes ```/``` that are required. E.g.

    ```foldername/``` **or**

    ```foldername1/foldername2/``` (to represent folders within folders (and so on...))

3. You may recursively specify files and folders.
    In case you need a certain filename (or extension) to not be committed within a series of folders you may want to recursively define a .gitignore entry. E.g.

    ```foldername/**``` **or** (to represent every file and folder under a directory recursively)

    ```foldername/**/*.txt``` (to represent every file with extension .txt under the main folder and any subfolder)