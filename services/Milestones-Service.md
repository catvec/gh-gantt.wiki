# Milestones Service
Actions related to ZenHub milestones.

# Table Of Contents
- [List](#list)

# List
Retrieve all milestones in a repository.  

Request:

- Repository Id (Required, String)
- Status (Optional, String)
	- Either "open" or "closed"
	- Defaults to "open"

Response:

- Milestones ([][[Milestone Model]])
