`mite_data` employs automated checks using both `pre-commit` and CI/CD using GitHub Actions. 

`pre-commit` applies checks only to new/modified files. The CI/CD workflow tests changed files on a pull request to main, and checks all files on a push to main (i.e. when a branch is merged into main).

Here, the automated checks are summarized (written for `mite_data v1.12`)

## `pre-commit`

- `mite-update`: runs `mite_data/main.py` to fetch protein .fasta-files and build metadata files
- `mite-validate`: runs `.github/mite_validation.py` to check for `pending` or `MITE9999999` tags, duplicate genpept/uniprot IDs, performs validation using `mite_extras`, and adherence to the JSON Schema in `mite_schema`
- `pytest`: runs pytest


## GitHub CI/CD

- `install`: runs package install
- `pytest`: runs pytest
- `mite-validate`: as `pre-commit` but testing all files



