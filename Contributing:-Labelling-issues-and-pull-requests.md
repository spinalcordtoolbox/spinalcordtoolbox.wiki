You **must** add labels to PRs and issues, as these are used to automatically generate the Changelog:

  * **Category:** Choose **one** label that describes the [category](https://github.com/neuropoly/spinalcordtoolbox/wiki/Label-definition#category) (white font over purple background).
  * **SCT Function:** Choose one or multiple labels corresponding to the SCT functions that are mainly affected by the PR (black font over light purple background).
  * **Cross-compatibility:** If your PR breaks cross-compatibility with a previous stable release of SCT, you should add the label ''compatibility''.
  * **Milestones:** Groups issues and PRs by release. SCT should always have an open milestone that corresponds to the next upcoming release. See [Versioning](https://github.com/neuropoly/spinalcordtoolbox/wiki/Misc:-Versioning) for more information.


### Category

Most issues and pull requests fall into the following categories. 

* `bug` if the change fixes a error in the code.
* `feature` if the change introduces a new functionality to SCT.
* `enhancement` if the change expands an existing functionality.
* `documentation` if the change is documentation related to SCT.
* `testing` if the change is test related to SCT.
* `installation` if the change alters the installation of SCT.

### Change impact (TODO: Outdated?)

The label points out the level of change the user will encounter after the change is integrated into the release. In most cases, the label is assigned on the pull request. 

* `fix:patch` the change does not alter the behaviour of SCT. In most cases, `bug`, `documentation` and `testing` fall in this category
* `fix:minor` the change either changes the API or the output of SCT. `feature` and `enhancement` are most probable.
* `fix:major`  the change is large enough that is no longer possible to guarantee backwards compatibility.

### The workflow phase (TODO: Outdated?)

In the spirit of the [Kanban board](https://en.wikipedia.org/wiki/Kanban_board) the label represent what state the issue is in.

1. `card:BACKLOG`: The issue is in the conception phase. It is a collection of ideas and not assigned to anyone yet.
2. `card:DESIGN_DISCUSSION`: The issue is up for discussion at the next meeting. At the meeting, the outcome and implementation is clarified and documented. For straight forward issues, the issue can bypass this state.
3. `card:TODO`: The issue is well defined and is assigned to someone.
4. `card:WORK_IN_PROGRESS`: The issue is currently worked on.
5. `card:TO_REVIEW`: A pull request is assigned to the issue and the pull request is currently under review.

Once the pull request is merged and the issue is closed, the card labels can be removed. For open issues with no card labels, they are placed under `card:BACKLOG` by default.

### Impact

The command name label are to point out which commands are impacted by the issue and pull request. You can add multiple commands if the change impacts a common dependency. 

