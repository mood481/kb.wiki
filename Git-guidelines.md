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
We adopt semantinc commits format according to conventionalcommits.org specification.

## General structure
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

## First line
A commit messages starts with a mandatory first line.

* Type of commit (mandatory): 
  
   Type is the first word of commit messge and it consists of a allowed noun (see list below) followed by the optional scope, optional !, and mandatory colon and space
  * `feat:` commit adds a new feature
  * `fix:` commit represents a bug fix
  * `chore:` 
  * `build:`
  * `ci:`
  * `docs:`
  * other words: `style:`, `refactor:`, `perf:`, `test:`

* Scope (optional):
 
  A scope consist of a noun describing a section of the codebase surrounded by parenthesis, e.g., `fix(contacts):`

* Breaking flag `!` (optional):

  If commit adds a breaking API changes (major version is updated) this flag can be used ([see spec for more details](https://www.conventionalcommits.org/en/v1.0.0/#specification))

* Description (mandatory)

  A short summary of the code changes, e.g., `fix: array parsing issue when multiple spaces were contained in string.`

## Body

A free-form body may be provided after the first line, providing additional contextual information about the code changes. The body must begin one blank line after the description.

Related information about related issue or ticket could be added here, e.g., `Resolves issue #45`.

## Footers

[Check spec for options and details](https://www.conventionalcommits.org/en/v1.0.0/#specification)

## Jetbrains plugin

* https://plugins.jetbrains.com/plugin/13389-conventional-commit