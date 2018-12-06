# Repositories Endpoints
Actions related to GitHub repositories.

# Table Of Contents
- [List](#list)

# List
Retrieve all of a user's GitHub repositories.  

## Request
`GET /api/v1/repositories`  

## Response

- `repositories` (Map[String][][[Repository Model]])
	- Keys in map are organization names
	- Values in map are lists of repository names
