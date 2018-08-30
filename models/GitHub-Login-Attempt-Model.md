# GitHub Login Attempt Model
Stores information about an authorization request to the GitHub API.  

Never returned by a service, stored in DB and used internally to verify GitHub 
login attempts.

## Data

- Id (Integer)
	- Unique Id
- Created On (Date time)
	- Date and time login attempt happened
	- Used to delete model after 5 minutes
- State (String)
	- Unique value given to the GitHub authorize endpoint and returned to 
		[[GitHub Auth Endpoints#exchange-oauth-code]]
	- Used to ensure that the request to login via GitHub came from the 
		application itself
        - 32 characters long to prevent others from guessing
