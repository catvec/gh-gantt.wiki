# ZenHub API Tokens Service
Actions related to [[ZenHub API Token Model]]s.

# Table Of Contents
- [Save](#save)
- [Get](#get)

# Save
Stores a ZenHub API token as a [[ZenHub API Token Model]].  

If a [[ZenHub API Token Model]] exists for the provided GitHub user id it will 
be replaced with the new ZenHub API token.

Request:

- GitHub User Id (String)
- ZenHub API Token (String)

Response: None

# Get
Retrieves a ZenHub API token for a GitHub user id.  

Request:

- GitHub User Id (String)

Response:

- ZenHub API Token (String)
