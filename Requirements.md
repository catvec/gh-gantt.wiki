# Requirements
System specifications.

# Table Of Contents
- [Users](#users)
	- [Login](#login)
	- [List Users](#list-users)
- [Repositories](#repository)
	- [List Repositories](#list-repositories)
- [Milestones](#milestones)
	- [List Milestones](#list-milestones)
- [Labels](#labels)
	- [List Labels](#list-labels)
- [Issues](#issues)
	- [Display Issues](#display-issues)
	- [Order Issues](#order-issues)
	- [Filter Issues](#filter-issues)

# Users
## Login
Login to GitHub via OAuth.  

Fulfilled by [[GitHub Auth Service#exchangeoauthcode]], 
[[GitHub Access Tokens Service#save]], [[GitHub Access Tokens Service#get]],
[[GitHub Login Endpoint]], and [[GitHub OAuth Callback Endpoint]]

TODO: Decide if we want to login via ZenHub for each user or have 1 ZenHub API token for the entire application.

## List Users
Retrieve all users who have participated in a repository.

Fulfilled by [[Users Service#list]]

# Repositories
## List Repositories
List all available GitHub repositories.  

Fulfilled by [[Repositories Service#list]]

# Milestones
## List Milestones
List all ZenHub milestones from a GitHub repository.  

Fulfilled by [[Milestones Service#list]].

# Labels
## List Labels
List all labels in a repository.

Fulfilled by [[Labels Service#list]]

# Issues
## Display Issues
Display issues from GitHub repository.  

Fulfilled by [[Issues Service#list]].  

Show:

- Issue name
- Estimate
- Labels
- Milestones
- Epics
- Assignees

## Order Issues
Determine in which order issues will be displayed.  

Fulfilled by [[Issues Service#list]].  

Order by:

- Issue's milestone start and end date
- Dependencies
- Hierarchy

## Filter Issues
Determine which issues should be displayed.  

Fulfilled by [[Issues Service#list]].  

Filter by:

- Time range (ex., daily, weekly, monthly)
- Milestones
- Assignees
- Status (ie., open or closed)
