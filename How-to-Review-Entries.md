## Overview

All submissions to the [MITE Submission System](https://mite.bioinformatics.nl/submission/) are automatically submitted as pull requests (PRs) to the `mite_data` GitHub repository. The reviewer pool is notified by email, and any registered reviewer can claim the entry by assigning themself to the PR. The reviewer inspects the preview and reviews it following the Review Guidelines laid out below. Reviewers can modify the pending entry to fix small issues. By approving the entry, the reviewer signs it with their ORCID. The system automatically updates the PR on GitHub and adds the tag "Reviewed".

## Review Guidelines

- [ ] Assign yourself to the PR
- [ ] Open the preview link to inspect the entry 
- [ ] Are the reaction(s) described as such in the linked literature reference(s)? If the reaction is abstract (i.e. not a specific substrate-product pair), does the reaction depict the **minimal, experimentally verified common substructure** the tailoring enzyme needs for the reaction?
- [ ] On the **Reaction Information** tab, does the **Tailoring** term accurately describe the reaction?
- [ ] On the **Reaction Information** tab, do the **Evidence** terms match the experimental data described in the reference(s)?
- [ ] In the reaction examples, is the **Intermediate** flag set correctly (i.e. Intermediate=True: product is not the end product of the pathway)
- [ ] Is the **Enzyme Name** correct? Multiple names should be separated by slashes ("/")
- [ ] Is the **Enzyme Description** concise?
- [ ] Are the **Database References** correct? Are they pointing to the correct organism as described in the literature reference(s)?
- [ ] Are the **Cofactors** correct? If they are missing, are there any cofactors known that can be added?

If all is correct, confirm the review by hitting `Approve`

<img width="392" height="98" alt="image" src="https://github.com/user-attachments/assets/31a5434b-881f-4664-b7a1-e73a39287030" />



## FAQs

- Q: Can entries be rejected? A: Yes, but it should be only in exceptional cases as defined in the [GOVERNANCE](https://github.com/mite-standard/.github/blob/main/GOVERNANCE.md) file. If necessary, corrections can also be discussed in the comments of the PR. Additional reviewers can be consulted by tagging them (e.g. @mmzdouc)
- Q: What is meant by the minimal common substructure? A: The minimal common substructure is the chemical structure that is recognized by the enzyme. Some enzymes are very specific and only accept a specific substrate, others are promiscuous and recognize a broader range of substrates. This information is a key asset of MITE and very important to get right. For instance, a halogenase that would chlorinate both a phenol and a kresole would accept the phenol as a minimal commonon substructure. I would not be correct to specify only the chlorination of a carbon atom, since the minimal common substructure would be greater.

<img width="1296" height="858" alt="image" src="https://github.com/user-attachments/assets/7bb4c1ab-b99b-4939-96cd-5d891b9fff90" />
Figure 1

