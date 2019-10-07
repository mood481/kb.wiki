# Setup
It's a good choice to have and use a Git GUI. Any time you do a rebase that's at all complex, or do anything where you're not 100% sure what's happening in the repo, pull up the graphical client. A selected suggestions:

* linux: GitFiend, git cola, gitk
* macos: Sourcetree, Gitup, gitk
* win: Sourcetree, GitAhead

Advanced IDEs like Visual Studio or Jetbrains products have intuitive and good visual tools to manage and view Git repo. 

## Config
Please, define your user data with known name and email:

````
git config user.name "Darth Vader"
git config user.email "darthvader@sith.org"
````


# Devel branches
Always, we work in a development branch, never in master or releases branches (usually they are protected). So, first at all we checkout a new local branch from main one (`master` generally). According team size, we choose between next strategies:

- For individuals or teams of 2 (o even 3) developers, we work in local/remote branch named like `dev_{programmer nick or name initials in lowercase}` and ask for merge/rebase changes of each branch when a version (for production or staging) is ready to release.
- For rest of teams, we have a main development branch (usually ´master`) and the environment branches (such as `staging` or `series-v2`, etc.). Any issue (task, improvement, hotfix...) must be a small piece that can be developed in a temporary feature branche (live in local and/or remote); once it's done a merge request is sent to related main branch.

# Rebase
We prefer the rebase-workflow, specially for not-small teams. This means you should use `git fetch` followed by `git rebase` rather than `git pull` (or you can use `git pull --rebase`). 

# Commit Messages
All commit messages must be compliant and fit next structure:

1. Mandatory summary at first line: 
* Type of commit: A starting imperative word (a verb) followed by colon: "Add: ...", "Fix: ...", "Drop: ..."
* A short sentence explaining what the commit does: "Add: billing info to contacts ..."
* The related component if necessary, wrapped in square brackets to the end of sentence: "Add: validations for financial data [contacts]..."
* Adding the related issue and action to perform over it, wrapped in brackets to the end of first line: "Fix: wrong column type [notifications] (resolves #311)"

2. Optional body after a blank line:
* Body is mandatory if commit is incomplete, so it's a work in progress. In this case, body starting with `WIP` acronym and necessary info: for instance, the involved issue or task and the pending items.
* The body is written in prose, with full paragraphs.
* The body explains: i) why and how the change was made; ii) any manual testing you did in addition to running the automated tests, iii) any aspects of the commit that you think are questionable and you’d like special attention applied to.
* If commit is related to any issue, includes here the action and number (see sample above) in last line.