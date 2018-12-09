# Issues Endpoints
Actions related to GitHub issues.

# Table Of Contents
- [List](#list)

# List
Retrieves a list of issues for a repository.  

By default returns all open issues in a repository. A series of filters can be 
provided to augment the results returned.  

Process:

- Get GitHub issues
	- Issues which match filter criteria are retrieved using the GitHub API
- Get ZenHub issue information
	- Issue estimate
	- If issue doesn't have estimate, default to 1
	- Milestone start dates
		- If milestone doesn't have start date, use created on date
- Assemble graph
	- Nodes are issues, edges are dependencies
	- Create root
	- Issue's parent is it's blocker issue
	- If no blocker issue parent is root
- Assign priority to issues
	- Priority = number of children
- Find ZenHub estimate points to time conversion
	- For each milestone
		- Find issue with highest number of children which are also in milestone
		- Sum up this chain's estimate points
		- Conversion: `(# days in milestone) / (# of estimate points in longest 
			chain)`
- Initialize work tables
	- Each assignee in each milestone has a separate work table
	- Work table holds date ranges assignee has work
	- Work table has add work method
		- Args: Work duration, Not before date time, No record
		- Returns Date range for work
		- Side effects: Records work in table if no record argument is false
	- Work tables discard weekends
	- Work tables use fractions of days as units, not hours. Allows users to 
		define their own working hours
- Calculate issue duration
	- Traverse graph
	- Start at root
	- Completely traverse each level before moving to the next
		- Level = How far away you are from root
	- Handle nodes in descending priority order
	- For each issue:
		- Get start and end date by calling add work method for correct
			milestone and assignee
			- If no assignee call add work method with no record arg set to true
				for each assignee and use the largest date returned
			- Set work duration to `(issue estimate points) * (milestone 
				estimate conversaion rate)`
			- If no parent set not before arg to null
			- If parent then set not before arg to parent's end date

## Request

- `repository` GitHub Id (String)
- `start_date` (Optional, Date time)
- `end_date` (Optional, Date time)
- `milestone_zenhub_ids` (Optional, []String)
- `assignee_github_ids` (Optional, []String)
- `status` (Optional, String)
	- Either "open" or "closed"
	- Defaults to "open"

## Response

- `issues` ([][[Issue Model]])
	- List of correctly ordered issues matching the provided filter criteria
