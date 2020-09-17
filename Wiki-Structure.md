### Sidebar

The sidebar of this Wiki is generated automatically from the pages in the Wiki using [`github-wiki-sidebar`](https://github.com/adriantanasa/github-wiki-sidebar) and a corresponding [Github Actions workflow](https://github.com/neuropoly/spinalcordtoolbox/actions?query=workflow%3A%22Update+wiki+sidebar+if+page+titles+have+changed%22). 

`github-wiki-sidebar` uses the characters `": "` to create a nested list. So, you must format your titles as `<Category>: <Page Title>`.

### Categories

There are currently 3 categories in use for this wiki:
 * `Contributing`: Guidelines and suggestions for contributing to SCT, such as Git usage or the setup of a development environment.
 * `Programming`: Code style conventions and design decisions for different components of SCT.
 * `Misc`: Anything that doesn't fit into the above two categories.

Because these categories are quite broad with many subpages (especially Misc), it is possible that this Wiki could be structured differently. If you have ideas for a different structure for the Wiki, please message @joshuacwnewton and/or discuss with other SCT developers.

### Configuring `github-wiki-sidebar`

The tool used by the GitHub Actions workflow has an `options.json` config file. This file is stored in the repository for this Wiki (`https://github.com/neuropoly/spinalcordtoolbox.wiki.git`). A copy of the contents of this file is provided below.

```json
{
  "menu": {
    "item": "{{#levelRepeat}}  {{/levelRepeat}}* [{{{title}}}]({{{link}}})\n",
    "category": "{{#levelRepeat}}  {{/levelRepeat}}* {{#link}}[{{{title}}}]({{{link}}}){{/link}}{{^link}}{{{title}}}{{/link}}\n{{{subitems}}}",
    "category-1": "![SpinalCordToolbox](https://github.com/neuropoly/spinalcordtoolbox/blob/master/documentation/imgs/logo_sct.png)\n\n{{{subitems}}}\n"
  },
  "rules": {
    "exclude": [
      "Commenting-2.md",
      "Compile-binaries-2.md",
      "Contributions-and-acknowledgement.md",
      "Data-organization.md",
      "Home.md",
      "How-to-use-GUI-with-Docker.md",
      "Label-definition.md",
      "Neuropoly's-spinalcordtoolbox.git-repository-guidelines.md"
    ],
    "order": [
      "General.md",
      "Programming.md",
      "Programming_Code-style.md"
    ]
  },
  "separator": ":-",
  "linkTemplate": "./%s",
  "menuFile": "_Sidebar.md",
  "multilang": false,
  "menuOnly": true
}
```

The documentation for this file is limited, but you may refer to the [Examples page](https://github.com/adriantanasa/github-wiki-sidebar/wiki/Examples) that `github-wiki-sidebar` provides for more help on how to configure it.