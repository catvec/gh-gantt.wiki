# GitHub Login Endpoint
Redirects the user to the GitHub OAuth login page with the correct parameters.

Actions:

- Creates and stores a [[Github Login Attempt Model]] in the database
- Redirects to `https://github.com/login/oauth/authorize`
	- With the `state` query parameter set to the login attempt model's 
		state field
	- With the `redirect_uri` query parameter set to the
		[[GitHub OAuth Callback Endpoint]]'s url, using the login attempt 
		model's id as the `login_attempt_id` URL parameter

## Request
`GET /api/v1/auth/github/login`  

## Response
Redirects to the GitHub API's authorize endpoint.
