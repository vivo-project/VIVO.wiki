# Project Branches

# Semantic Versioning

*Some background (please remove from final draft):  I proposed semantic versioning to the VIVO Steering Group in 2015 (see https://goo.gl/OiqCyr ) The proposal was never approved. It can, of course, be recycled.  The concern is for a major release that does not contain end user features, and so can not be easily marketed to institutional stakeholders.  The recent discussion of VIVO 1.10 vs VIVO 2.0 recently replayed these concerns. Mike*

# Release Policies

# Process for Suggesting Changes
Development contributions and collaboration take place primarily in this repository on GitHub and in [Jira](https://jira.duraspace.org/projects/VIVO). When changes for revision (pull requests) are submitted, they must adhere to the following criteria:

1. There should be a Jira issue that explains the reason for the change and serves as a platform for issue-level discussion. Discussion regarding code details should take place directly on a pull request in the comments or as line notes.
1. The changes must be made in a branch and submitted as a pull request.
1. The submitted pull request must reference the associated Jira issue.
1. Changes on the branch should be squashed into one commit, with a reasonable commit message, and one parent commit that is the latest revision. Multiple commits are allowed when they are logical, but this should generally be avoided as it usually indicates that there are too many changes happening on one branch.
1. When the developer feels that a pull request is ready for final consideration, they must label the pull request as "Ready for Review".
1. Once a pull request is labelled "Ready for Review", the [committers](https://wiki.duraspace.org/display/VIVO/VIVO+Committers) have 5 business days to provide feedback or indicate approval or ambivalence.
1. If necessary, the pull request may be labelled as "More Time Needed".
1. A pull request may be merged when 2 or more committers (excluding the author) have responded with 👍/+1, and after 5 business days have passed with no committers having responded with 👎/-1 nor "More Time Needed". 
1. Minor updates, such as those that affect only whitespace and typo fixes may be merged according to the rules above without waiting for 5 business days.
1. No pull request may ever be merged by the author of the pull request.

# Process for Merging Changes
After a pull-request has been reviewed and is ready to be committed to the code base...

## In GitHub
1. Squash-merge in GitHub
1. Ensure that merge commit comment does not include trivial notes (e.g. Removed whitespace)
1. Ensure that merge commit contains link to JIRA ticket (e.g. Resolves with `link-to-jira-ticket`)
## In JIRA
1. Close JIRA ticket
1. Change status to Fixed (or status that is appropriate)
1. Add link to GitHub commit in JIRA comment
1. Select next release for appropriate project for Fix Version
