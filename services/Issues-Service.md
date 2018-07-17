# Issues Service
Actions related to GitHub issues.

# Table Of Contents
- [List](#list)

# List
Retrieves a list of issues for a repository.  

By default returns all open issues in a repository. A series of filters can be provided to augment the results returned.  

Request:

- Repository Id (String)
- Start date (Optional, Date time)
- End date (Optional, Date time)
- Milestone Ids (Optional, []String)
- Assignee Ids (Optional, []String)
- Status (Optional, String)
	- Either "open" or "closed"
	- Defaults to "open"

Response:

- Issues ([][[Issue Model]])
	- List of correctly ordered issues matching the provided filter criteria
