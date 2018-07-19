# GitHub OAuth Callback Endpoint
HTTP endpoint users are redirected to after granting GH Gantt access to their 
GitHub account via OAuth.  

Action:

- Checks that the `state` query parameter matches the state value stored in the 
	[[GitHub Login Attempt Model]] specified by the `login_attempt_id` URL 
	parameter
- Calls the [[GitHub Auth Service#exchangeoauthcode]] method with the `code` 
	query parameter


## Request
`GET /api/v1/auth/github/callback/:login_attempt_id`  

URL Parameters:

- `login_attempt_id` (Integer)
	- Id of [[GitHub Login Attempt Model]] which holds the correct `state` 
		query parameter value

Query Parameters:

- `code` (String)
	- Temporary code to be exchanged for a longer living access token
- `state` (String)
	- Must match the state value stored in the [[GitHub Login Attempt Model]] 
		specified by the `login_attempt_id` URL parameter
	- Used to prevent cross site forgery attacks

## Response
Redirects to the app homepage.
