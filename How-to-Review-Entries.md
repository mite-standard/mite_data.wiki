## Overview

All submissions to the [MITE Submission System](https://mite.bioinformatics.nl/submission/) are submitted as draft pull requests (PRs) to the `mite_data` GitHub repository. The reviewer pool is notified, and reviewer use the accompanying link to inspect a preview of the new or modified existing entry. Reviewers can modify the pending entry, then add their ORCID, and download the entry. Then, they attach the entry file to the pull request. During release preparation, the pull request is updated with the reviewed file and merged into the main branch. A new release is prepared, which is automatically pulled to Zenodo, from where it can be downloaded (e.g. when updating the MITE webpage).

## Review procedure

- The PR creation automatically notifies the complete reviewer pool by email. Any of the reviewers can pick up the Issue by assigning themselves. Entries can also be reviewed by multiple reviewers, who are all credited
- The reviewer uses the review link to access the preview of the pending entry
- The reviewer checks the entry, especially regarding database crosslinks, references, and reaction details
- The reviewer can use "Edit entry" to fix issues
- If necessary, corrections can also be discussed in the comments of the PR.
- Once an entry is ready, the reviewer can download the entry (this automatically adds the orcid), and attaches the entry file to the PR as comment
- During the monthly update, the file will be added to the Pull Request, and final checks are performed (e.g. duplicate entries).
- Once the Monthly Pull Request is merged into the Main Branch, it is uploaded to Zenodo, from where the data is pulled into the MITE webpage.

## FAQs

- Q: Can entries be rejected? A: Yes, but it should be only in exceptional cases as defined in the [GOVERNANCE](https://github.com/mite-standard/.github/blob/main/GOVERNANCE.md) file.

