The following process relates to all work that results in contribution to any of the projects in [vivo-project](https://github.com/vivo-project) GitHub organization.
This process details the interaction between the [VIVO JIRA issue tracker](https://jira.lyrasis.org/projects/VIVO/) and GitHub pull-requests.

# JIRA Workflow States
[[images/jira-workflow-states.png]]

# JIRA Development Process
1. Create a [JIRA ticket](https://jira.lyrasis.org/projects/VIVO/)
   - "Sprint" field will not be available for update - must be added by Committer
   - Initially in the "Received" state
   - Committers will be notified and can "Open" the ticket
1. Assign yourself to the ticket (see: Assignee field)
1. Start work on the ticket
   - Click the "Start Work" button
   - Create a git branch for the work (often times named: vivo-1234, where 1234 is the JIRA identifier)
1. When work is ready for review...
   - Push git branch to your GitHub fork, and create a pull-request to vivo-project
   - Click the "Start Review" button
   - Add link to your pull-request as a comment in the JIRA ticket
1. Review will happen..
   - If all is well:
      - The pull-request will be merged
      - The ticket will be "Closed", and a link to the commit to vivo-project will be added as a comment in the ticket
   - If there are code review comments/requests:
      - Comments will be made in GitHub, on your pull-request
      - JIRA ticket will be "Reopened"
1. If ticket was "Reopened":
   - Make updates to your vivo-1234 branch, adding another commit which will automatically update your pull-request
   - Follow steps detailed in "When work is ready for review..."
