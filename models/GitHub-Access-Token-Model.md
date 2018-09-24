# GitHub Access Token Model
Stores a GitHub access token for a specific user.  

This model will never be returned by a service. Instead it will be used 
internally to authenticate with the GitHub API.

## Data

- GitHub User Id (String)
- Encrypted Access Token (String)
	- Encrypted GitHub API token
