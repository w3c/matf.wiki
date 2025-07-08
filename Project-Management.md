# GitHub Configuration
To enable effective project management, the following has been configured:
* The GitHub Project[Auto-add to project](https://github.com/orgs/w3c/projects/147/workflows/48237473) Workflow is on and configured to add any item with `Type=Task` to the project. This causes these items to display on the [Project Board](https://github.com/orgs/w3c/projects/147).
* Two [labels](https://github.com/w3c/matf/issues/labels) can be used to indicate blocking issues:
  * `blocked` = this issue is blocked by another issue
  * `blocking` = this issue is blocking another issue
* The [Project Board](https://github.com/orgs/w3c/projects/147) has the following tabs:
  * Backlog - A Kanban board displaying all issues with `Type=Task` and their current status:
     * To Do – Item hasn’t been started
     * In Progress – Currently being worked on
     * For discussion – Items with diverging feedback that need discussion in a meeting
     * Ready for vote – Queued for group vote
     * Done – Completed (merged, closed, or resolved otherwise)
  * Parent issue view - A Kanban board displaying all issues with `Type=Task` grouped under their parent Definition or Success Criterion.
  * Team capacity - A list view displaying issues with `Type=Task` assigned to each team member
  * Roadmap - A roadmap view displaying issues with `Type=Task` by start/end date
  * My items - A list view displaying issues with `Type=Task` assigned to you
## Creating Issues
* Issues for a single Definition or Success Criterion should be set to `Type=Feature`. This makes it easier to find all parent issues in the [Issues list](https://github.com/w3c/matf/issues).
* All "todo" items should be created as sub-issues to a parent Definition or Success Criterion issue.
  * Set the type to `Type=Task` so it appears on the [Project Board](https://github.com/orgs/w3c/projects/147).
  * Follow this naming convention:
     * For Success Criterion: "SUB - 2.4.2 - Page Titled - _Issue Description_"
     * For Definitions: "SUB - Definition of "keyboard interface" - _Issue Description_"


