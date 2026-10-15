# Creating MITE entries

| Question   | Answer  |
|---------------|--------------------|
|Where can I learn more about the reaction SMARTS format used in MITE?|MITE uses two resources as references: the [Daylight SMARTS reference](https://www.daylight.com/dayhtml/doc/theory/theory.smarts.html) and the [RDKit book](https://www.rdkit.org/docs/RDKit_Book.html#reaction-smarts). As a rule of thumb, MITE accepts reaction SMARTS that RDKit also accepts, except CXSMARTS.|
|For reactions where the substrate is tethered to a coenzyme (e.g. via a thioesther to coenzyme A of PCP). Do I need to draw the co-factor too?|No, just indicate the cofactor with a wildcard after the sulphur (e.g. [here](https://bioregistry.io/mite:MITE0000418)|
|In the reaction, there is an essential non-covalent co-factor. How can I depict this in the reaction SMARTS?|Co-factors can be specified in the respected form field and should not be included in the reaction SMARTS|
|Should I specify stoichiometrically balanced reactions?|No, balanced reactions are not required. While MITE can accept balanced reactions, its aim is to generalize reactions as much as possible. For balanced reaction, please consider submitting entries to the Rhea database instead.|
|The tailoring enzyme that I want to describe requires another, non-tailoring enzyme to function properly. How can I submit the latter to MITE?|MITE only describes tailoring enzymes, and therefore, the latter enzyme is out of scope and does not receive an entry on its own (e.g. a CoA-ligase that activates the substrate by loading it on coenzyme A). Instead, such enzymes can be added as "Auxiliary Enzymes" to the enzyme that does the actual tailoring.|
|My reaction affects a long peptide. Do I need to draw the complete peptide?|Yes, the full peptide must be provided, but we offer a [convenient tool](https://mite.lisc.univie.ac.at/structure/peptide) to generate a SMILES string from an amino acid sequence.|
|My substrate/product contains a substructure which can be drawn in different resonance forms. Which structure should I describe?|Describing the delocalization of electrons in a chemical structure (e.g. an 1,3-diketone) is challenging. While such resonance forms can be described by specifying multiple possible reaction SMARTS (or SMILES), they should be covered only if they are the reaction center and essential for the reaction to take place.|
|Does MITE accept intramolecular reactions?|Yes, MITE also accepts intramolecular reactions, with some conditions: They must be i) intramolecular on both the substrate and the product side, e.g. `(a.b)>>(a.b)`; ii) 'normal' and intramolecular reactions are not allowed to be mixed in the same reaction SMARTS.|

# MITE Project

|Question|Answer|
|--------|-------|
|How is my contribution credited? How can I become a co-author on the next MITE publication?|During data submission, it is possible to specify an ORCID, which is then displayed associated to the entry on the MITE website. For details on authorship criteria, please see the document on project [Governance](https://github.com/mite-standard/.github/blob/main/GOVERNANCE.md).|


*Author(s) of this page: Mitja M. Zdouc*

