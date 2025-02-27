## Overview

All submissions to the [MITE Submission System](https://mite.bioinformatics.nl/submission/) are first screened to detect any problematic content, and then uploaded as Issues to the `mite_data` GitHub repository. After review by one or more Reviewers, the MITE JSON entries are attached to the currently open Monthly Update Pull Request into the Main Branch. At the end of the month, the release is prepared, final checks are performed, and the update is merged into the Main Branch. This update is automatically pulled to Zenodo, from where it can be downloaded (e.g. when updating the MITE webpage).

## Review procedure

- The Issue creation automatically notifies the complete Reviewer pool by email. Any of the Reviewers can pick up the Issue by assigning themselves. The Reviewer that assigns themselves first is the Lead Reviewer, and any other Reviewers are Auxiliary Reviewers. The Lead Reviewer is ultimately responsible for preparing the final version of the entry.
- The Lead Reviewer checks the content for factual correctness, especially with regard to the reaction SMARTS substrate specificity.
- If necessary, corrections can be specified and discussed in comments.
- The Lead Reviewer acts as moderator and is responsible to prepare the final version of the submission (as code block '``` ```').
- All participating Reviewers add their ORCIDs to the "reviewers" field in the changelog of the MITE entry; the placeholder ID "BBBBBB..." is removed.
- Once the review is completed, the "Reviewed" label is added to the issue.
- During the monthly update, the file will be added to the Pull Request, and final checks are performed (e.g. duplicate entries).
- Once the Monthly Pull Request is merged into the Main Branch, it is uploaded to Zenodo, from where the data is pulled into the MITE webpage.

## FAQs

- Q: Can entries be rejected? A: Yes, but it should be only in exceptional cases as defined in the [GOVERNANCE](https://github.com/mite-standard/.github/blob/main/GOVERNANCE.md) file.

