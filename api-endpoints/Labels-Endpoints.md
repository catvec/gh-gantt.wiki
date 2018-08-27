# Labels Endpoints
Actions related to GitHub issue labels.

# Table Of Contents
- [List](#list)

# List
Lists all labels in a repository.  

## Request
`GET /api/v1/labels`  

Query parameters:

- `repository_github_id` (String)

## Response

- `labels` ([][[Label Model]])
