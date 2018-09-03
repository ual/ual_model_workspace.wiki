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

Then, "clone" a project hosted on Github. This downloads a local copy to your computer.

````
git clone https://github.com/ual/urbansim_parcel_bayarea.git
cd urbansim_parcel_bayarea
````

(This command line interface is called a [shell](https://en.wikipedia.org/wiki/Bash_(Unix_shell)).)

If Git repeatedly asks for your Github.com login credentials, there's a way to permanently register them (I forget the details; try Googling it).