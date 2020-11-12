# Issue labeling

### Mandatory labels

The following labels are **mandatory** for issues, as they help with triaging and project management:

 * [ ] **Category:** Choose **one** label that describes the category of issue. [_(Filter: `category`)_](https://github.com/neuropoly/spinalcordtoolbox/labels?q=category%3A)
 * [ ] **Context:** Choose one or multiple labels corresponding to the area of SCT's API or CLI affected by the changes. [_(Filter: `context`)_](https://github.com/neuropoly/spinalcordtoolbox/labels?q=context%3A)
 * [ ] **Priority:** Choose **one** of the three labels describing the urgency of the issue. [_(Filter: `priority`)_](https://github.com/neuropoly/spinalcordtoolbox/labels?q=priority%3A)
 * [ ] **Version milestones:** Groups issues and PRs by release. SCT should always have an [open milestone](https://github.com/neuropoly/spinalcordtoolbox/milestones) that corresponds to the next upcoming release. See [Versioning](https://github.com/neuropoly/spinalcordtoolbox/wiki/Misc:-Versioning) for more information.

### Optional labels

The following labels are **strongly recommended** whenever appropriate, as they help with triaging and project management:

 * [ ] **Scope**: If an issue is either a very simple or very complex task, it may be particularly suited for certain kinds of contributors, so you should add either the [`good first issue`](https://github.com/neuropoly/spinalcordtoolbox/labels/good%20first%20issue), [`good internship project`](https://github.com/neuropoly/spinalcordtoolbox/labels/good%20internship%20project), or [`epic`](https://github.com/neuropoly/spinalcordtoolbox/labels/epic) labels.
 * [ ] **Design discussion**: If your issue involves a hypothetical feature or change that needs further input to pin down the design, add the [`needs-discussion`](https://github.com/neuropoly/spinalcordtoolbox/labels/needs-discussion) label.
 * [ ] **Upstream**: If your issue is caused by third-party packages or services used by SCT, add the [`upstream`](https://github.com/neuropoly/spinalcordtoolbox/labels/upstream) label.
 * [ ] **Won't fix**: If SCT developers have no intention of addressing a request, the [`wontfix`](https://github.com/neuropoly/spinalcordtoolbox/labels/wontfix) label should be added.
 
# Pull request labeling

### Mandatory labels

The following labels are **mandatory** for pull requests, as they are used to automatically generate the changelog.

 * [ ] **Category:** Choose **one** label that describes the category of issue. [_(Filter: `category`)_](https://github.com/neuropoly/spinalcordtoolbox/labels?q=category%3A)
 * [ ] **Context:** Choose one or multiple labels corresponding to the area of SCT's API or CLI affected by the changes. [_(Filter: `context`)_](https://github.com/neuropoly/spinalcordtoolbox/labels?q=context%3A)
 * [ ] **Version milestones:** Groups issues and PRs by release. SCT should always have an [open milestone](https://github.com/neuropoly/spinalcordtoolbox/milestones) that corresponds to the next upcoming release. See [Versioning](https://github.com/neuropoly/spinalcordtoolbox/wiki/Misc:-Versioning) for more information.

### Optional labels

The following labels are **strongly recommended** whenever appropriate, as they help with managing releases.

 * [ ] **Compatibility**: If your PR breaks cross-compatibility with a previous stable release of SCT, you should add the label ''compatibility''. Changes with this label necessitate a new major release, so please [plan accordingly](https://semver.org/#if-even-the-tiniest-backwards-incompatible-changes-to-the-public-api-require-a-major-version-bump-wont-i-end-up-at-version-4200-very-rapidly).