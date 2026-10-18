# Overview

MITE follows a rolling release cycle, with approximately monthly releases (depending on the number of submission and review speed).
Releases are created by one of the maintainers, who merge new and modified existing MITE entries into the `main` branch. Only entries that have been reviewed and have passed the automated validation checks are eligible to be included in the next release.

## Background

While MITE entries can be inspected and interacted with via the [MITE Website](https://mite.bioinformatics.nl/), they are primarily managed via their [GitHub repository](https://github.com/mite-standard/mite_data). This repository provides version control, validation functionality, and an uninterrupted audit trail. 

MITE follows the Git branching model, meaning that the "ground truth dataset" lives in the `main` branch (see Fig. 1A). New entries and modifications to existing entries can only be created via a pull request (PR) into the main branch (Fig 1B), and need to undergo review and automated validation checks. This allows for a high level of control about what is being added to the "ground truth dataset", which is prerequisite for a gold-standard database which MITE aims to be.

Importantly, this branching workflow is run automatically in the background whenever a user contributes to MITE via the [MITE Website](https://mite.bioinformatics.nl/) or a reviewer performs an entry. This design guides best practices without requiring participants to be aware of these principles. The only participants that need to be aware of the full workflow are the maintainers of the repository.

<br>
<img width="801" height="226" alt="Visualization of Git branching model" src="https://github.com/user-attachments/assets/8a1b44dd-bdaf-43ad-9a46-bad5c8dbb502" />

Fig. 1: MITE follows the Git branching model. A) for each new or modified existing entry, a feature branch is branched out of the main branch. B) entries undergo review by MITE reviewers. C) Only if an entry is approved and passes all validation checks, the feature branch can be merged back into the main branch. The feature branch is deleted and the entry now resides in the canonical dataset.

### Pull request status

There are four types of pull request statuses:

- Draft PRs: these stubs represent incomplete user submissions. Any draft PRs older than 10 days can be safely discarded (closed and branches deleted)
<br>
<img width="322" height="54" alt="image" src="https://github.com/user-attachments/assets/15889183-9469-4835-ba0d-c24066dce898" />
<br>

- Regular PRs: these represent complete user submissions before review. Their automated tests have not yet passed (indicated by ❌). You can view the CI/CD log to get information why their status has not yet passed, as described below.
<br>
<img width="323" height="62" alt="image" src="https://github.com/user-attachments/assets/08b96c72-e0a1-49ba-b9fd-dfd38f02e81f" />
<br>

- Reviewed but failing PRs: these represent reviewed user submissions where tests still fail (indicated by ❌). You can view the CI/CD log to get information why their status has not yet passed, as described below.
<br>
<img width="363" height="53" alt="image" src="https://github.com/user-attachments/assets/854895f0-bfb7-49f5-8316-345fe552b89c" />
<br>

- Reviewed and passing PRs: these represent reviewed user submissions passing all tests (indicated by ✔)
<br>
<img width="363" height="53" alt="image" src="https://github.com/user-attachments/assets/fdae74cd-5217-457a-a75f-a80c58c82f47" />
<br>

### CI/CD Status

CI/CD run via GitHub Actions can tell you more about reasons for failure. For that, you need to inspect the respective run.

- Click the ❌ symbol and click on `Details`
<br>
<img width="772" height="117" alt="image" src="https://github.com/user-attachments/assets/7b2d6c22-ca63-4f0b-a30d-8c587447d090" />
<br>

- A new window will open and the logs will be visible, where the reason for failure is described. In this case, the entry has not been reviewed yet and is still pending. Additionally, a temporary file used for the review process is still present that does not follow the file naming convention. Both these errors will be fixed automatically once the entry is reviewed.
<br>
<img width="1140" height="146" alt="image" src="https://github.com/user-attachments/assets/d0599931-f486-476d-aa98-7df890a45b09" />
<br>

- In another (cnostructed) case, the UniProt ID has been malformed. This example can be fixed by providing the correct UniProt ID.
<br>
<img width="1271" height="146" alt="image" src="https://github.com/user-attachments/assets/b514e9cb-f62e-49e7-a4cd-a396c9cad4ff" />
<br>

## How to create a new release

*Nota bene: this step-by-step guide assumes that you have maintainer rights in the [mite_data repository](https://github.com/mite-standard/mite_data) and can merge entries. Also, all releases have to be first discussed and coordinated with the MITE coordinators.*

#### 1) Inspect the open PRs (=pending entries).

All passing reviewed entries can be merged. For all failing reviewed entries, check the logs for the reasons, and try to fix it. You can edit files in place using the GitHub GUI.
<br>
<img width="332" height="155" alt="image" src="https://github.com/user-attachments/assets/80ffa063-03c4-481e-8f8e-63c4e2b04d54" />
<br>

For new entries, you have to assign a new MITE ID. This should be the next-higher number (e.g. if the last MITE ID was 'MITE0000262', the new one should be 'MITE0000263'). Take care to not use any [reserved accessions](https://github.com/mite-standard/mite_data/blob/main/reserved/reserved_accessions.json).

#### 2) Merge entries into main

Once entries are reviewed and passing, merge them to main one by one, using the GitHub GUI.
<br>
<img width="714" height="263" alt="image" src="https://github.com/user-attachments/assets/1638c40c-2549-44ad-9cd0-5d86c6300633" />
<br>

This will automatically trigger the updating of the data artifacts in mite_data (derived from other data). You can inspect the status via the Actions tab. Again, if there are errors popping up (which they usually should not), inspect and take appropriate measures.

#### 3) Manually trigger the release validation workflow

Once all entries are merged to main, go to the Actions tab and select the `Prepare release` workflow.
<br>
<img width="340" height="137" alt="image" src="https://github.com/user-attachments/assets/4633bc78-f120-474e-90c6-274d3dfde82d" />
<br>

On the right-hand side, click the button `Run workflow`. Be aware that this workflow is time-expensive and may take a few minutes to run. 
<br>
<img width="354" height="250" alt="image" src="https://github.com/user-attachments/assets/b8721dd7-57f1-40f8-9d41-2d7fbece03e0" />
<br>

#### 4) Prepare the release

Only if the workflow has successfully passed, you can start preparing the release. Modify the following files (e.g. using the GitHub GUI)

- [ ] `pyproject.toml`: update the version (only minor; e.g. 1.x)
- [ ] `CHANGELOG.md`: update the changelog and describe the new release

Then, you can create a new Release via the GitHub GUI. See also the README for further details.

#### 4) Finishing 

Once the release is prepared, it is automatically grabbed and archived by [Zenodo](https://zenodo.org/records/18806474). Go check if the release has been synced (if not, there is likely an issue with the metadata - investigate). To complete the release, you have to also update another repository, [mite_web_extras](https://github.com/mite-standard/mite_web_extras). See the respective [Wiki for next steps](https://github.com/mite-standard/mite_web_extras/wiki/Create-a-new-release)

## Troubleshooting

1. The automated artifact updates have caused a merge conflict! How can I fix that?
This happens when an entry PR was manually merged and the automatically created artifacts were not successfully merged by the GitHub Bot before another entry PR was (manually) merged.
In this case, the conflicting PR must be closed, and the artifacts must be generated locally.

*Nota bene: the following instructions assume that you have a working development installation of [mite_data](https://github.com/mite-standard/mite_data/)*

Take note of the missing artifacts and run the following code

```
git pull
uv run python pipeline/create_artifacts_single.py entry1.json
```

Once all artifacts have been generated, they can be pushed back to remote.





