# Requirements
System specifications.

# Table Of Contents
- [Repositories](#repository)
- [Milestones](#milestones)
- [Issues](#issues)
- [Users](#users)
- [Labels](#labels)

# Repositories
## Get Repositories
List all available GitHub repositories.  

Fulfilled by [[Repositories Service#get]]

# Milestones
## Get Milestones
List all ZenHub milestones from a GitHub repository.  

Fulfilled by [[Milestones Service#get]].

# Issues
## Display Issues
Display issues from GitHub repository.  

Fulfilled by [[Issues Service#get]].  

Show:

- Issue name
- Estimate
- Labels

## Order Issues
Determine in which order issues will be displayed.  

Fulfilled by [[Issues Service#get]].  

Order by:

- Issue's milestone start and end date
- Dependencies
- hierarchy

## Filter Issues
Determine which issues should be displayed.  

Fulfilled by [[Issues Service#get]].  

Filter by:

- Time range (ex., daily, weekly, monthly)
- Milestone
- Assignee
- Status (ie., open or closed)

# Users
## Get User
Retrieve a user.

# Labels
## Get Labels
Get all labels in a repository.

TODO: Decide how much detail we want to save from the GitHub API
Mirror all user, label, issue information in a database to search? Mirror only some in database and cache the rest?
