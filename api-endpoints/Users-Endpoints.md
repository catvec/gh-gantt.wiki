# Users Endpoints
Actions related to GitHub Users.

# Table Of Contents
- [List](#list)
- [Search](#search)

# List
List all users who have participated in a repository's issues.

## Request
`GET /api/v1/users/list`

Query parameters:

- `repository_github_id` (String)

## Response

- `users` ([][[User Model]])


# Search
Search for a user by name.

## Request
`GET /api/v0/users/search`

Query parameters:

- `name` (String)

## Response

- `users` ([][[User Model]])
