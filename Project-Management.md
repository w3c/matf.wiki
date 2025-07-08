# GitHub Configuration
To enable effective project management within MATF, the following GitHub configuration is being used.

## Project Board
* The GitHub Project [Auto-add to project](https://github.com/orgs/w3c/projects/147/workflows/48237473) Workflow is on and configured to add any item with `Type=Task` to the project. This causes these items to display on the [Project Board](https://github.com/orgs/w3c/projects/147).
* The [Project Board](https://github.com/orgs/w3c/projects/147) has the following tabs (views):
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

⚠️ Note: Only issues that are linked to the MATF project will appear in the views above. 

## Issue Types and Naming
* Issues for a single Definition or Success Criterion should be set to `Type=Feature`. This makes it easier to find all parent issues in the [Issues list](https://github.com/w3c/matf/issues). Definitions and Success Criteria should follow this naming convention:
  * For Success Criterion: "'Success Criterion 2.5.7 - Dragging Movements - Level AA'
  * For Definitions: 'Definition of "cross-platform framework"'
* All "todo" items should be created as sub-issues to a parent Definition or Success Criterion issue with `Type=Task` so they appear on the [Project Board](https://github.com/orgs/w3c/projects/147). Sub-issues should follow this naming convention:
  * For Success Criterion: 'SUB - 2.4.2 - Page Titled - _Issue Description_'
  * For Definitions: 'SUB - Definition of "keyboard interface" - _Issue Description_'

## Issue Labels
* The `definition` label should be applied to any Definition
* The `blocked` and `blocking` [labels](https://github.com/w3c/matf/issues/labels) can be used indicate a dependency between issues:
  * `blocked` = this issue is blocked by another issue
  * `blocking` = this issue is blocking another issue
  * When using these labels, you should also provide a link to the related issue in the Issue Description.
     * Blocked by: Issue #
     * Blocking: Issue #

### How to Use

* After meetings, create sub-issues under the relevant parent issue instead of listing actions in meeting notes
* Assign Features and Tasks (parents issues and sub-issues) to team members

