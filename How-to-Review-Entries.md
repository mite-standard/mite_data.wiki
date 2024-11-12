## Overview

All submissions to the [MITE Submission System](https://mite.bioinformatics.nl/submission/) are first screened to detect any problematic content, and then uploaded as Issues to the `mite_data` website. After review by one or more Reviewers, the MITE json entries are attached to the currently open Monthly Update Pull Request. At the end of the month, the release is prepared, final checks are performed, and the update is merged into main. This update is automatically pulled to Zenodo, from where it can be downloaded (e.g. when updating the MITE webpage.

## Review procedure

- During the Issue upload, the complete reviewer pool is notified. Any of the Reviewers can pick up the Issue by assigning themselves. This is on a first-come-first-served principle; the Reviewer that assigns themselves first is the Lead Reviewer, and any other Reviewers following can be Auxiliary Reviewers. The Lead Reviewer is ultimately responsible for preparing the final file (see below)
- The Lead Reviewer checks the content for factual correctness. Any submission via the MITE submission portal should have passed the automated checks of `mite_extras` (i.e. when the reaction SMARTS is applied, does the substrate lead to the product(s)?), but it does not hurt to double-check.
- The Lead Reviewer can fix any concerns and posts the updated file content in a comment; the Lead Reviewer adds their ORCID to the reviewer list.
- The Lead Reviewer removes the `BBBBBB...` reviewer ID which is only a placeholder indicating all validation steps have passed.
- Any concerns by other Reviewers can be addressed/discussed in the Issue. All participating Auxiliary Reviewers are eligible that their ORCIDs are taken up in the reviewer list of the file
- Once all concerns are resolved, the Lead Reviewer prepares the final file content as a separate json-file and attaches it as a file attachment to the Issue and links the PR to the currently open Pull Request
- During the Monthly Update, the file will be taken and added to the Pull Request, where it undergoes final corrections, and is then merged into `main`.
