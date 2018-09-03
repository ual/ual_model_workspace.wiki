Started by Sam Maurer, Sep 2018. Additions welcome.

## Intro and setup

[Git](https://en.wikipedia.org/wiki/Git) is a version control system for collaborative coding projects. It's like Dropbox, but with every sync and merge done manually.

"Git" is a command-line app that runs on your computer. "Github" is a website that hosts Git-based projects.

You'll use Git on the command line to:
- download ("clone") a project hosted on Github
- select (or "check out") the code branch you want to work with
- save ("commit") additions and changes to the tracked files
- upload ("push") your changes to Github
- download ("pull") remote changes to your computer

You'll use the Github web interface to:
- create new code branches
- initiate a merge ("pull request") to bring changes from a working branch into the master branch
- document and execute the merge
- run track-changes ("diffs") to compare versions of the code
- provide feedback, track issues, edit the wiki
- run automated tests, create versioned releases

### Getting started 

Git is pre-installed on Mac and Linux (use the Terminal app or equivalent to access the command line). There are various GUI apps -- sometimes useful, but not necessary. (On Mac there's a free one made by Github and a paid one called Git Tower.)

To download a project, first use the command line to navigate to the directory where you want to create a folder for the project. On a Mac, if you drag an icon into the Terminal window it will paste the associated path.

````
pwd  # display the current directory
cd /absolute/or/relative/path  # change directory (use .. to move up a level)
````

Then, "clone" a project hosted on Github. This downloads a copy to your computer.

````
git clone https://github.com/ual/urbansim_parcel_bayarea.git
cd urbansim_parcel_bayarea
````

(The command line interface is called a [shell](https://en.wikipedia.org/wiki/Bash_(Unix_shell)).)

If Git repeatedly asks for your Github.com login credentials, there's a way to permanently register them (I forget the details; try Googling it).


## General workflow

This is a workflow that we've found works well for multi-person projects: Before starting a work session, create a new branch. Periodically save your work to this branch. When a set of work is finished, use the web interface to create a "pull request" (PR) to merge your branch into the master codebase. Use the PR message field to explain and document the material you're adding. 

Using pull requests will help avoid and resolve code conflicts, will communicate to others on the team what changes you've made, and will help create a clear record of our work. You can either merge a pull request yourself, or ask a colleague to review it first.

Here are the steps in more detail:

1. In the web interface, create a new "branch". Give it a short name without spaces. This should correspond to a small or medium-sized task, perhaps a day or two of work.

2. In the terminal, download ("pull") the remote changes and then activate ("check out") the branch.

    ````
    git pull
    git branch  # display the active branch
    git checkout branch-name  # activate a different branch
    ````

   The visible files on your computer will correspond to the branch you've checked out in Git. The other versions are still there, just hidden.

3. Add and edit files however you like.

4. Periodically, "commit" your changes to Git's tracking system. New files have to be added before running the "commit" command. Files that are already being tracked can be included automatically.

    ````
    git status  # display list of new and edited files
    git add /path/to/a/new/file
    git commit -a -m "One-line description"  # a = all, m = message
    ````

5. "Push" your new commits to Github to make them visible in the web interface.

    ````
    git push
    ````

6. When you're ready to merge your work into the "master" codebase, go to the web interface, select your branch, and create a "pull request" (PR).

    Use the message field to explain and document your work. You can either merge the pull request yourself, or ask a colleague to review it first.

7. Cleanup. After merging the PR, the web interface will give you the option to delete your working branch. This is usually a good idea. Back in the command line, download the remote changes and switch back to another branch.

    ```
    git checkout master
    git pull
    ```


## Tips and troubleshooting

If you forget to include a "commit" message, Git will drop you into a command line text editor to provide one. Often this is Vim, which has an inscrutable interface. Type `:q <return>` to exit.

It's fine to leave some files untracked, like runtime cache files. To prevent them from coming up every time you run "git status", you can create a text file named ".gitignore" and list them in it.
