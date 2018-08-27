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
	- Get issue dependencies, milestones, epics, and estimate info using the 
		ZenHub API
- Calculate issue duration
	- Ensure all issues have an estimate
		- If an issue does not have an estimate set the estimate to a configured 
			default value of 3
	- Determine every issue's parent duration
		- If the issue is assigned to a milestone
			- The parent duration is the end - start date of the milestone
			- An issue being directly assigned to a milestone takes precedent 
				over all other milestone relationships
		- If the issue is part of an epic, or is an epic, which is part of a 
			milestone
			- The parent duration is the end - start date of the epic milestone
			- If the issue is assigned to multiple epics which have different
				milestones use the earliest start date and the latest end date 
				from all the milestones
	- Find total number of estimate points in the parent duration
	- Divide the issue's estimate by the total number of estimate points in 
		the parent duration
	- Multiple the divided estimate number by the parent duration = issue 
		duration
- Construct issue DAG
	- A directed acyclic graph representing issues and their dependencies
	- Build assignee unaware DAG
		- First build a DAG using issue dependency information
		- Then sort topologically
		- Traverse DAG in topologically sorted order
			- Place issues with no dependencies after the issues that are in the
				same milestone
	- Build assignee aware DAG
		- Track a separate head for each developer
			- Track a head for unassigned issues as well
			- Each starts with the earliest issue assigned to the developer
			- When adding issues to the graph add the issue after the assigned 
				developers current head node
				- HEAD -> new issue
				- As a post requisite of the head node
			- When adding new issues still also respect the dependencies to 
				other issues that existed before (From ZenHub)
		- Traverse the assignee unaware DAG in topologically sorted order
		- For each issue add it after the correct assignee's head
		- TODO: Think about how to ensure that unassigned issues still end up in
			the correct order time wise, to respect the milestone
	- TODO: Figure out how the assignee aware DAG can be topologically sorted 
		and have issues being completed in parrallel, maybe trip a part of the 
		assignee away DAG and then topologically sort
	- TODO: Figure out how to make more efficient, maybe so 2 DAGs don't have 
		to be created
	- 
	- TODO: Figure out how to handle issues with no start / end dates, only 
		duration
		- If an issue is not dated then order the issue next in the sequence of
			time available
		- Construct dependencies between the not dated issue and the issue that 
			comes before it in the sequence of time available to achieve correct 
			ordering
	- TODO: Take into account multiple developers
		- Pretending no issues are blocked by one another: Developer A's task 
			can be completed at the same time as developer B's task
		- When determining sequence / timing of issues have a separate sequence 
			for each developer, b/c than can work in parallel
		- Perhaps make a dag with a starting node for each developer, where 
			each developer's first assigned issue is the start node, and then 
			you build out their sub-graphs lines. These sub graphs can reference 
			nodes for other developer's issues to determine the path needed to 
			complete issues
			- This could be done by maintaining a HEAD reference for each 
				developer in the graph, and added the next task for that dev 
				after the head
	- To achieve correct ordering for UI epics always list all their children 
		as blockers
	- 
- Determine issue completion order
	- Topological sort is used to obtain the order in which issues must be 
		completed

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
