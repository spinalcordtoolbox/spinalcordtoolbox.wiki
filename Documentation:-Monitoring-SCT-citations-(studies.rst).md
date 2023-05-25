# studies.rst

The [`studies.rst`](https://github.com/spinalcordtoolbox/spinalcordtoolbox/edit/master/documentation/source/overview/studies.rst) page (rendered as [studies.html](https://spinalcordtoolbox.com/overview/studies.html)) is where SCT displays notable papers that have used SCT in their methods. 

### Monitoring new publications

To make monitoring easier, we have set up automated Google Scholar alerts that track new citations on SCT's main papers. To stay on top of these alerts, please make sure you are following the [`#sct_citations`](https://app.slack.com/client/T034UD4QN/C04AM27N7A7) channel on NeuroPoly's internal slack.

### Updating studies.rst

Once you have received an alert for a new publication, please use the following steps to update `studies.rst`:

1. First, delete any duplicate alerts in the channel. (We are tracking multiple SCT-adjacent publications, and often a publication will cite multiple at once, so we often get duplicate messages in the channel. It's generally best to keep only the "SCT" citation alert if possible. It's also best to try to keep one alert email per publication, to enable a discussion thread for each citation.)
2. Next, try to obtain a full-text version of the paper (using a [PolyMtl.ca](http://polymtl.ca/) account to log into various journals/publishers websites, or by anonymously making a request on Sci-Hub's request forum)
3. Navigate to the "References" section of the paper to get the citation # within the paper (e.g. [14], etc.)
4. Ctrl + F for the citation number to try to find the citation in context
5. Evaluate the nature of the reference to see if it's worth including:

    * If it's a basic "Literature review"-esque citation, where SCT is cited purely as a related effort in the field to give context for a new (but separate) method, then you can ignore the citation.
    * If the paper itself is a review paper, and SCT is highlighted as a prominent method in the field, then you should include it on the gsheet, but not on the website.
    * If the paper uses SCT as part of its procedures / analysis, but is a Master's/PhD Thesis, or is a Conference submission, then you should include it on the ghseet, but not on the website.
    * If the paper is a clinical study that uses SCT as part of its procedures / analysis, then you should include it on both the gsheet and website.

6. Next, start a thread on the citation's Slack message in `#sct_citations`, describing the nature of the use of SCT (or lack of use), and ideally including a screenshot/quote from the paper that shows exactly where SCT was mentioned.

7. Depending on the status of the paper, mark the citation's Slack message in `#sct_citations` with an emoji to indicate that it's been taken care of.

#### Emoji Legend

* `❔` = Report is unavailable through PolyMTL institutional access, and needs to be requested via sci-hub's web forum. (Or, the status of the paper is unclear. For example, there may be uncertainty over whether SCT was actually used.) 
* `❌` = Report is available, but the citation does not sufficiently use SCT to include in the gsheet/website.
* `✅` = Report is available, and the citation contains a sufficient use of SCT.
* `👍` = Report has been added to the gsheet and/or website.

8. If the paper is to be included, then it should be added to one or both of:

    * The [studies.rst](https://github.com/spinalcordtoolbox/spinalcordtoolbox/edit/master/documentation/source/overview/studies.rst) page within the documentation. (NB: We used to open PRs for these additions, but they were almost always rubber-stamp approvals, so Julien and I have started committing directly to master.)
    * The "[studies_citing_SCT](https://docs.google.com/spreadsheets/d/1Utmf-btG7uXmu7RCBBx7fIKobm6yvXstX2Psc-UR2HA/edit#gid=0)" spreadsheet in the NeuroPoly Google Drive. (NB: If you do not have access to this document, please speak to Julien.)

9. Lastly, if the paper was significant enough to be included on the website, then you should also forward/share the alert message from the `#sct_citations` channel to the `#sct_general` channel. This helps to open up a dialogue to discuss the new citation with the lab at large.

> _**NB:** There has been some discussion about automating parts of this workflow ([#3169](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/3169#issuecomment-1084726741)). (Especially interesting is automating step 8; in other words, taking the metadata from a Google Scholar link, and automatically formatting it so that the metadata can be easily copied and pasted without manual formatting.) A sample script has been created in [#3170](https://github.com/spinalcordtoolbox/spinalcordtoolbox/pull/3170/files), but work is needed to make it suitable for daily usage. You may want to invest some time in fixing up the script to save yourself some time and effort._