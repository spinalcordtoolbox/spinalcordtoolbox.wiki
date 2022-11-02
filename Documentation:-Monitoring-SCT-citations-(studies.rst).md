# studies.rst

The [`studies.rst`](https://github.com/spinalcordtoolbox/spinalcordtoolbox/edit/master/documentation/source/overview/studies.rst) page (rendered as [studies.html](https://spinalcordtoolbox.com/overview/studies.html)) is where SCT displays notable papers that have used SCT in their methods. 

### Monitoring new publications

To make monitoring easier, we have set up automated Google Scholar alerts that track new citations on SCT's main papers. To stay on top of these alerts, please make sure you are following the [#sct_general](https://app.slack.com/client/T034UD4QN/CB27THD2T) channel on NeuroPoly's internal slack.

### Updating studies.rst

Once you have received an alert for a new publication, please use the following steps to update `studies.rst`:

1. Try to obtain a full-text version of the paper (using a [PolyMtl.ca](http://polymtl.ca/) account to log into various journals/publishers websites, or by anonymously making a request on Sci-Hub's request forum)
2. Navigate to the "References" section of the paper to get the citation # within the paper (e.g. [14], etc.)
3. Ctrl + F for the citation number to try to find the citation in context
4. Evaluate the nature of the reference to see if it's worth including:

    * If it's a basic "Literature review"-esque citation, where SCT is cited purely as a related effort in the field to give context for a new (but separate) method, then you can ignore the citation.
    * If the paper itself is a review paper, and SCT is highlighted as a prominent method in the field, then you should include it.
    * If the paper is a clinical study that uses SCT as part of its procedures / analysis, then you should include it.

5. If the paper is to be included, then it should be added to both:

    * The [studies.rst](https://github.com/spinalcordtoolbox/spinalcordtoolbox/edit/master/documentation/source/overview/studies.rst) page within the documentation. (NB: We used to open PRs for these additions, but they were almost always rubber-stamp approvals, so Julien and I have started committing directly to master.)
    * The "[studies_citing_SCT](https://docs.google.com/spreadsheets/d/1Utmf-btG7uXmu7RCBBx7fIKobm6yvXstX2Psc-UR2HA/edit#gid=0)" spreadsheet in the NeuroPoly Google Drive. (NB: If you do not have access to this document, please speak to Julien.)

6. Depending on the status of the paper, mark the citation's Slack message with an emoji to indicate that it's been taken care of.

    * ❓ = Report is unavailable through PolyMTL institutional access, and needs to be requested via sci-hub's web forum
    * ✅ = Report is available, and the citation was added to the gsheet and website
    * ❌ = Report is available, but the citation was not added to the gsheet and website
