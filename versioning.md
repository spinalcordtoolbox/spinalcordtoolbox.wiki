Version is indicated in file **version.txt**:

    X.Y_dev       development
    X.Y_betaZ     beta
    X.Y           stable version
    X.Y.Z.        patch for version X.Y

### Versioning pipeline:
![github_branches](https://cloud.githubusercontent.com/assets/2482071/10404982/17eae938-6ea4-11e5-85f9-f2d942b2a73f.png)

### Checklist for creating a new release:
- update CHANGES.md, then commit+push
- checkout branch: release
- merge master --> release
- edit version.txt, commit, then push
  - example: 3.0
- In Terminal: create a package then upload it on Sourceforge
- on GitHub: create new release (new tag will be created automatically)
  - **IMPORTANT**: add "v" before tag version. Example: v3.0 
  - **IMPORTANT**: choose Target: release
  - In the description, copy/paste this: https://github.com/neuropoly/spinalcordtoolbox/blob/master/CHANGES.md

### Checklist for creating a new patch:
- update CHANGES.md, then commit+push
- copy the specific files on a local station
- checkout branch: release
- edit version.txt
- copy the specific files to the appropriate folders (e.g., /scripts)
- commit + push
- on GitHub: create new release (new tag will be created automatically)
  - choose Target: release
- In Terminal: create patch folder
- Upload patch on sourceforge

Useful links:
http://semver.org/