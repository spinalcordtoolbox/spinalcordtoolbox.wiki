# Release versioning 

Spinal Cord Toolbox uses 2 different versioning conventions:

## Main SCT package

Previously, SCT used Semantic Versioning for its releases. Historically, though, the dev team encountered [4 main complications](https://github.com/spinalcordtoolbox/spinalcordtoolbox/pull/3700#discussion_r819869323) with semantic versioning that, when combined, caused the team to only ever release a new version of SCT once there were significant enough changes to _warrant_ a new release. 

As a result, there were only ever 0-1 patch releases for every minor release. Given the lack of patch releases, during a meeting in 2021, the SCT dev team discussed the question "Does it even make sense to follow semantic versioning anymore?". The end result of this discussion was that the SCT team would stick entirely to minor/major releases, with "minor" releases being the typical release (e.g. 5.5, 5.6, 5.7), and "major" releases denoting some large/significant change representing a new era of SCT (e.g. 6.0, 7.0).

NB: If/when SCT becomes pip-installable, issuing patch releases will become much more viable, and so we should reconsider returning to semantic versioning.

## Binary and data dependencies

For our binary and data dependencies, releases are sporadic and often unplanned. 

For these kinds of packages, NeuroPoly defaults to date-based release names:

- `r20200101`
- `r20220518`
- etc.