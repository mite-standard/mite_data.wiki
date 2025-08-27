## Overview

All submissions to the [MITE Submission System](https://mite.bioinformatics.nl/submission/) are submitted as draft pull requests (PRs) to the `mite_data` GitHub repository. The reviewer pool is notified by email, and any registered reviewer can claim the entry by assigning themself to the PR. The reviewer inspects the preview and reviews it following the Review Guidelines laid out below. Reviewers can modify the pending entry to fix small issues, then add their ORCID, and download the entry. Then, they attach the entry file to the pull request, and add the tag "Reviewed".

## Review Guidelines

- [ ] Assign yourself to the PR
- [ ] Open the preview link to inspect the entry 
- [ ] Does the reaction(s) have a blue highlight to them? If not -> missing reaction SMARTS indexing.
- [ ] Are the reaction(s) described as such in the linked literature reference(s)?
- [ ] On the **Reaction Information** tab, does the **Tailoring** term match the described reaction?
- [ ] On the **Reaction Information** tab, do the **Evidence** terms match the experimental data described in the reference(s)?
- [ ] In the reaction examples, is the **Intermediate** flag set correctly (i.e. Intermediate=True: product is not the end product of the pathway)
- [ ] Is the **Enzyme Name** correct? Multiple names should be separated by slashes ("/")
- [ ] Is the **Enzyme Description** concise?
- [ ] Are the **Database References** correct? Are they pointing to the correct organism as described in the literature reference(s)?
- [ ] Are the **Cofactors** correct? If they are missing, are there any cofactors known that can be added?
- [ ] Post-review: Download the entry, attach the file as a comment to the PR, and add the **Reviewed** tag


## FAQs

- Q: Can entries be rejected? A: Yes, but it should be only in exceptional cases as defined in the [GOVERNANCE](https://github.com/mite-standard/.github/blob/main/GOVERNANCE.md) file. If necessary, corrections can also be discussed in the comments of the PR. Additional reviewers can be consulted by tagging them (e.g. @mmzdouc)

