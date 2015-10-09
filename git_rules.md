## Branches
- **master**: default branch used for development. Please use "pull requests" instead of "merge" if you wish to submit large changes to this branch.
- **release**: used for releases. Nobody (except Benjamin and Julien) can push on this branch.
- FOR PROJECTS: "yourInitials_project". Example: ``jca_moco``, ``bdl_propsegImprovements``
- FOR ISSUES: "issue_XXX". Example: ``issue_345``

Please delete branches that you don't use anymore.

See schematics about branches here:
https://cloud.githubusercontent.com/assets/2482071/10404982/17eae938-6ea4-11e5-85f9-f2d942b2a73f.png

More info about branch management here:
https://github.com/neuropoly/spinalcordtoolbox/issues/443

## Issues

#### Report an issue
When reporting issue, **always** indicate: data, syntax and error.
Example here: https://github.com/neuropoly/spinalcordtoolbox/issues/444

#### Solve an issue
  - NEVER solve an issue directly on Master (except for minor issues). Instead, open a Branch (see below)
  - Fix the issue on your branch, and indicate issue number in the commit.
  - DO NOT close issue by yourself. Send an email to the project manager first (Benjamin or Julien). The issue will then be closed when changes are pushed to master.

## Commit message

```
BUG:   - a change made to fix a runtime issue (crash, segmentation fault, exception, incorrect result)
OPT:   - a performance improvement, optimization, enhancement
BIN:   - binaries
NEW:   - new functionality added to the project (e.g., new function)
REF:   - refactoring (edits that don't impact the execution)
DOC:   - changes not related to the code (comments, documentation, removing/renaming file, ...).
TEST:  - for adding or changing tests
DEV:   - related to development (under /dev folder)
INST:  - a modification in the installation/package creation of the toolbox
```

Git doc: http://git-scm.com/documentation