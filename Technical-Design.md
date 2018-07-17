# Technical Design
Document detailing the implementation details of GH Gantt.

# Table Of Contents
- [Authentication](#authentication)
- [Services](#services)
- [Frontend](#frontend)

# Authentication
The GH Gantt app deals with 2 scopes of authentication:

- User -> App
- App -> GH

## User -> App
User to app authentication validates a GH Gantt user's identity with the GH Gantt app.  

JSON Web Tokens will be used for this purpose.  

The subject claim of JWTs used by GH Gantt will store a user's GitHub user Id.

## App -> GH
App to GitHub authentication allows GH Gantt to retrieve user information from GitHub.

GH Gantt will retrieve an OAuth token via the standard GitHub OAuth flow.  

This OAuth token will be stored in the database associated with a specific GitHub user.  

The OAuth token will be encrypted with an application wide secret.

# Services
GH Gantt breaks different concerns into different services.  

Services communicate with the frontend and each other via GRPC.  

Services will not be split out into separate servers. Instead they will run under one monolithic application. The
concept of services is not to split code bases but to organize endpoints with a common purpose.  

Services will be written in Go.

# Frontend
React Js will be used to display data to the user.  

The frontend will use GRPC to communicate with services.  

The frontend will be written in Dart and transpiled to javascript.
