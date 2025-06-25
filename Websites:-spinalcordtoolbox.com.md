# spinalcordtoolbox.com

This website is where we host builds of SCT's Sphinx-based [**Documentation**](https://github.com/spinalcordtoolbox/spinalcordtoolbox/wiki/Documentation%3A-Building-the-documentation). We use [ReadTheDocs](https://readthedocs.org/projects/spinalcordtoolbox/) for building and hosting the documentation. We also use a custom spinalcordtoolbox.com domain that was purchased using Namecheap.

## ReadTheDocs settings

This section highlights some key ReadTheDocs settings that we've chosen.

### `stable` vs. `latest`

ReadTheDocs has the ability to automatically update the documentation based on `git` activity. Instead of manually choosing a specific branch or commit that you want to display as your default documentation, ReadTheDocs can intelligently determine which version of the docs to display:

- `latest`: Will display the newest commit on the "main" branch of your choice. This will automatically update the docs whenever new changes are merged.
    - Pros: Lets you push urgent fixes (e.g. typos) that go live immediately.
    - Cons: Makes things awkward if you wish to push a PR that has unreleased code changes (i.e. before the stable release is made) because any corresponding documentation changes will go live immediately.
- `stable`: Will display the newest _tagged version_. This means that the docs will only update when a new release is created.
    - Pros: Ensures that the docs stay in sync with the stable releases (meaning it is safe to push "unreleased" changes to the main branch).
    - Cons: Can't push urgent doc fixes, since docs don't get updated right away.

Because of these pros and cons, SCT has settled on a "middle ground" solution: [a **manually-created** `stable` branch](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4798). This mostly functions the same as ReadTheDocs' `stable` feature, except you can also manually push changes to it whenever you'd like. 

#### Updating the `stable` branch

It is very simple to push changes to the stable branch that will go live immediately:

```bash
# Fixing a typo
git checkout stable
nano README.md  # open a file and make a change
git commit -m "Fix typo in README.md"
git push

# Backporting changes from a PR that got merged to `master`
git checkout stable
git cherry-pick <commit hash of merged PR>
git push
```

> [!NOTE]
> The `stable` branch will be automatically remade every time a new release is created (`create-release.yml`). So, any changes that were made to `stable` in between releases will be wiped out. Make sure that any typo fixes, etc. also get pushed to the `master` branch as well so that they will be preserved.