# Legacy Endpoints
This page details the legacy HTTP endpoints which currently exist in the server.  

These endpoints will soon be refactored into GRPC service methods and this page 
will be deleted.

# Table Of Contents
- [Issues Endpoints](#issues-endpoints)
	- [Get All Issues](#get-all-issues)

## Issues Endpoints
### Get All Issues
GET `/api/issues`  

Retrieves all GitHub issues.  

#### Request
No parameters.

#### Response
Body:  

- `issues` (`[]zenhub.DepIssue`): List of GitHub issues
	- A `zenhub.DepIssue` is a 
	  [GitHub Issue](https://godoc.org/github.com/google/go-github/github#Issue) 
	  with additional `blocking` and `blocked_by` fields. Which indicate 
	  dependency information.
- `errors` (`[]String`): Array of error messages. Always empty when HTTP code 
	200.

