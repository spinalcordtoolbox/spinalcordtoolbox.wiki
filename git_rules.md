## Issues

When reporting issue, **always** indicate: data, syntax and error.

Example here: https://github.com/neuropoly/spinalcordtoolbox/issues/79

Please also indicate issue number in the commit.

DO NOT close issue by yourself-- please send me an email first. The issue will be closed when changes are pushed to master (not your branch).

## Branches

- Name of branch:
  - FOR PROJECTS: "yourInitials_project". Example: ``jca_moco``, ``bdl_propsegImprovements``
  - FOR ISSUES: "issue_XXX". Example: ``issue_345``
- Delete branches that you don't use anymore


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