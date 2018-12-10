# Repositories Endpoints
Actions related to GitHub repositories.

# Table Of Contents
- [List](#list)

# List
Retrieve all of a user's GitHub repositories.  

## Request
`GET /api/v1/repositories`  

Query parameters:

- `additional_users` ([]String)
	- Names of additional GitHub users to return repositories for
	- By default the endpoint will return repositories for the authenticated
		user and the organizations they belong to. Use this parameter to include
		custom users.

## Response

- `repositories` (Map[String][][[Repository Model]])
	- Keys in map are organization names
	- Values in map are lists of repository names
