# GH Auth Token
Stores a GitHub authentication token for a specific user.  

This model will never be returned by a service. Instead it will be used internally to authenticate with the GitHub API.

## Data

- Id (String)
	- GH Gantt unique id
- User Id (String)
	- GitHub Id
- Token (String)
	- Encrypted GitHub API token
