# GitHub Access Tokens Service
Actions related to [[GitHub Access Token Model]]s.

# Table Of Contents
- [Save](#save)
- [Get](#get)

# Save
Stores the provided GitHub access token in a [[GitHub Access Token Model]].  

Uses the GitHub API to determine the id of the GitHub user the access token was 
issued for.  

If a [[GitHub Access Token Model]] already exists for the user it is updated 
with the new access token.

Request:

- Access Token (String)

Response: None

# Get
Retrieves a GitHub access token for the specified user.

Request:

- GitHub Id (String)

Response:

- Access Token (String)
