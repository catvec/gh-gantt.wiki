# Milestones Endpoints
Actions related to ZenHub milestones.

# Table Of Contents
- [List](#list)

# List
Retrieve all milestones in a repository.  

## Request
`GET /api/v1/milestones`  

Query parameters:

- `repository_github_id` (String)
- `status` (Optional, String)
	- Either "open" or "closed"
	- Defaults to "open"

## Response

- `milestones` ([][[Milestone Model]])
