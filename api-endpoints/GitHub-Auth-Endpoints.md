# GitHub Auth Endpoints
Authenticates a user via GitHub using OAuth.  

# Table Of Contents
- [GitHub Login](#github-login)
- [Exchange OAuth Code](#exchange-oauth-code)

# GitHub Login
Redirects the user to the GitHub OAuth login page with the correct parameters.

Actions:

- Creates and stores a [[Github Login Attempt Model]] in the database
- Redirects to `https://github.com/login/oauth/authorize`
	- With the `state` query parameter set to the login attempt model's 
		state field
	- With the `redirect_uri` query parameter set to the application homepage

## Request
`GET /api/v1/auth/login`  

## Response
Redirects to the GitHub API's authorize endpoint.

# Exchange OAuth Code
Exchanges a short lived GitHub OAuth code for a longer living GitHub access 
token and stores it in a [[GitHub Access Token Model]] using the 
[[GitHub Access Tokens Service]].

## Request
`POST /api/v1/auth/exchange`  

Body:

- `code` (String)
- `state` (String)
	- State parameter provided by GitHub OAuth redirect

## Response

- `auth_token` (String)
	- JWT for GH Gantt application
