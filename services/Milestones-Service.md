# Milestones Service
Actions related to ZenHub milestones.

# Table Of Contents
- [Get](#get)

# Get
Retrieve all milestones in a repository.  

Request:

- Repository Id (Required, String)
- Status (Optional, String)
	- Either "open" or "closed"
	- Defaults to "open"

Response:

- Milestones ([][[Milestone Model]])
