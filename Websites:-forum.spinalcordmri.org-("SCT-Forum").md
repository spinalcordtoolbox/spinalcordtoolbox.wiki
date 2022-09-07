# Spinal Cord MRI Forum / SCT Forum

The webforum ["forum.spinalcordmri.org"](https://forum.spinalcordmri.org/) is a subdomain of the [**spinalcordmri.org**](https://github.com/spinalcordtoolbox/spinalcordtoolbox/wiki/Websites%3A-spinalcordmri.org) website. The forum was [originally envisioned](https://github.com/neuropoly/onboarding/issues/71#issuecomment-1008948573) as a general web forum and community for discussing MRI processing, acquisition, etc. However, despite this original intended purpose, the spinalcordmri.org forum is often colloquially referred to as the "SCT Forum", because the most active part of the forum is the ["SCT"](https://forum.spinalcordmri.org/c/sct/8) subsection. 

The SCT subsection is meant for users to ask questions and discuss their usage of SCT (troubleshooting syntax, reporting bugs, figuring out how to properly apply SCT to their datasets, etc.)

> **NB:** You may be wondering why SCT doesn't use [GitHub Discussions](https://github.com/spinalcordtoolbox/spinalcordtoolbox/discussions) for this purpose instead. This is because forum.spinalcord.org was created years before GitHub Discussions was available, and in those years, we have slowly fostered a community and a knowledge bank. Migrating the forum to GitHub would be quite destructive, as we would lose the community and the bank of posts we have built.

## Source code / Web hosting

Even though the parent site, spinalcordmri.org, is [created using Jekyll/GitHub Pages](https://github.com/spinalcordtoolbox/spinalcordtoolbox/wiki/Websites%3A-spinalcordmri.org), the tech for the forum itself is completely separate. Instead, the forum is run using Discourse as its software, and DigitalOcean as the hosting platform.

For admins who wish to access the cloud server hosting the forum software, you will need to create a Digital Ocean account, then be granted access to [NeuroPoly's DigitalOcean team](https://cloud.digitalocean.com/account/team?i=fff1bd), then navigate to the [forum.spinalcordmri.org droplet](https://cloud.digitalocean.com/droplets/127632647/) for configuration.

> **NB:** Additional information about the setup and configuration of the DigitalOcean droplet can be found in the [`README.md`](https://github.com/spinalcordmri/spinalcordmri.github.io#readme) within the spinalcordmri.org source code repo.

## Forum Moderation

The forum is moderated by SCT's developers. If you are a core developer for SCT, you should have created an account on the forum, and then been given administrator access.

The roles and responsibilities of forum moderators include:

* Setting up notifications for new posts on the SCT subsection of the forum.
* Responding to user questions and bug reports by helping them to troubleshoot.
* Creating new issues on GitHub whenever a problem on the forum needs to be fixed in the SCT source code.
* Providing updates for users whenever their problems have been fixed.
* Monitoring any spam or bot accounts, and taking action when appropriate.