This is a protocol on how to create a new release for mite_data

## Step-by-step guide

0. If not already available, create a new release branch
1. For all reviewed Submissions, download MITE JSON files
2. Link Issues to the new release branch (to close them automatically once branch is merged into main)
3. Give new entries appropriate accession IDs (replace 'MITE9999999' with incremental count)
4. Bump version in metadata, add CHANGELOG entry. Every release is a "minor" version
5. Run mite_data pipeline on entires: generate images, download fasta files, re-generate metadata, create BLAST DB
6. Create pull request into main
7. Automated checks (CI/CD pipeline) must pass
8. Last round of review (sanity-check to detect any obvious issues)
9. Merge into main
10. Create new Release -> pulled to Zenodo
11. Rebuild website