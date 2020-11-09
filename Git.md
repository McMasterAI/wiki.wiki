WIP...

# Contents

1. [**Overview**](#overview)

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

# **Basic Commands**

## git clone

This is the first thing that you're going to want to do before you start working on a git project. This allows you to make a copy of the source code that is stored in the cloud on your local machine. The syntax for this (in the terminal) is:

```git clone <git repo URL>```

The git repo URL can easily be found on GitHub on the project's homepage.

## git checkout

This may be a the second option that you need to perform before you start working on the code. That will depend on the project structure. This command allows you to change the code on your local machine to another *branch*. A branch is another version of the source code which is stored in the same repository. Branches are mainly used for development to avoid affecting the main version of the source code when you are working on the codebase.

```git branch <branch-name>```

The list of branch names can be found on the homepage of the GitHub repo.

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

Committing your code is the second step in the process of getting new code onto the git server.
