# GitHub Auth Service
Authenticates a user via GitHub using OAuth.  

# Table Of Contents
- [ExchangeOAuthCode](#exchangeoauthcode)

# ExchangeOAuthCode
Exchanges a short lived GitHub OAuth code for a longer living GitHub access 
token and stores it in a [[GitHub Access Token Model]] using the 
[[GitHub Access Tokens Service]].

Request:

- Code (String)

Response: None
