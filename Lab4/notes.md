# Lab 4: Git & GitHub

**Name:** Garvit Khurana

## Question 1
`--global` saves the setting for my whole user account, so it applies to every repository on my computer. If I left it out, the setting would only apply to the current repository (and the command would fail outside a repo).

## Question 2
The `.git` folder appeared in `ls -a` but not in `ls`. It holds the repository's whole history and settings, such as commits, branches and config.

## Question 3
Git was offering to track roughly the files and folders in my coding-cafe directory, including the .venv folder and its many files. The .venv folder contains Python environment files that I did not write, so it should not be tracked by Git.

## Question 4
The `.venv/` entries (and `__pycache__`/`.pyc` files) disappeared from the untracked list. `.gitignore` showed up as a new untracked file instead.

## Question 5
It should be committed, not ignored, because it is part of the project. Committing it means everyone who clones the repo ignores the same files.

## Question 6
`README.md` moved from "Untracked files" to "Changes to be committed". In the three-places model, it went from the working directory to the staging area.

## Question 7
Git printed `[main (root-commit) f8c541d] Lab work so far`, followed by `5 files changed, 19 insertions(+)` and a list of the files it created. So 5 files changed.

## Question 8
The first seven characters (`f8c541d` for my first commit) are the short commit hash. It is a unique ID for that commit, used to refer to that specific commit, for example to inspect it or go back to it.

## Question 9
The four steps are: edit the files, check with `git status`, stage with `git add`, and save with `git commit`.

## Question 10
GitHub automatically shows `README.md` on a repository's front page, so by convention it is the "start here" file that introduces the project to visitors.

## Question 11
`gh auth login` logged me in through the browser and saved a token for Git. Git uses that stored login when I push, so it does not ask for a password.

## Question 12
The README is showing, rendered as formatted text. GitHub displays `README.md` on the front page by convention.

## Question 13
No. Pushing only copies my commits to GitHub. My local history stays exactly the same.

## Question 14
A private repository exists on GitHub, but only I and the people I invite can see it. If no repository existed, there would be nothing online at all: no URL, no backup, and nothing for the TAs to access.
