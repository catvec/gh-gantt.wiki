# ZenHub API Tokens Endpoints
Actions related to [[ZenHub API Token Model]]s.

# Table Of Contents
- [Save](#save)
- [Get](#get)

# Save
Stores a ZenHub API token as a [[ZenHub API Token Model]].  

If a [[ZenHub API Token Model]] exists for the provided GitHub user id it will 
be replaced with the new ZenHub API token.

## Request
`POST /api/v1/zenhub/token`  

Body:

- `github_user_id` (String)
- `zenhub_api_token` (String)

## Response
None

# Get
Retrieves a ZenHub API token for a GitHub user id.  

## Request
`GET /api/v1/zenhub/token`  

Query parameters:

- `github_user_id` (String)

## Response

- `zenhub_api_token` (String)
