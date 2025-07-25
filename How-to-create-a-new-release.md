Releases should be created about once per month to add the pending entries created by MITE contributors.

* Merge reviewed pull requests into main (*nota bene*: do not forget to replace files with reviewed ones, remove the "pending" status, and coin a new MITE accession number)
* Once all entries are merged, pull the changes, create a new local feature branch, update the CHANGELOG and pyproject.toml, and run `hatch run python ./mite_data/main.py` and `hatch run python .github/mite_validation.py` to update metadata and download missing fasta files 
* Merge the feature branch into main
* Create a new release and publish. This will pull the new release to Zenodo
* Update `mite_web`