# OpenMS Developer Meeting 2019 in Belgrad

### Fill survey: https://de.surveymonkey.com/r/denbi-course?sc=cibi&id=000194

# Key topics

* How OpenMS can make a difference.
  * Integration into public repositories (current problems and updates)
  * Integration into large-scale mass spec processing facilities
  * Developer and user outreach
  * User interfaces

* Small topics:

* Topics:

WG ID and Quant structure / file format:
  - ID datastructure: featureXML/idXML support for spectral library search (which one to use?) and SiriusAdapter 
  - ID datastructure: Internal strucure of Metabolites identification (featureXML - PeptideIdentification) 
ID datastructure:
[ID Datastructure Discussion](https://github.com/OpenMS/OpenMS/wiki/Retreat-2018---internal-data-structure-discussion)
  - MzTab extension 1.1 (Lars)
  - SQLite-based file format

WG QC:
  - QC - potential ways forward (mzQC, what about QC tools?, integrate 3 different solutions somehow?)
  - QC for PEP / FDR? 

WG ROpenMS:
  - Rcpp from pyOpenMS pxd files? Alternatives?

WG deconvolution of chimeric spectra:
  - Single spectrum feature detection (Lars?)

WG SLIM labeling:
  - export isotope intensities in meta value -> export to mzTab

WG JS views:
  - lazy loading API of KNIME

## badly needed hackathons
  - support Protein-terminal modifications https://github.com/OpenMS/OpenMS/issues/1922

## Day 1: Sunday 07.04.2018
* Arrival

## Day 2: Monday (kitchen helper: Hendrik, Timo)
* Morning
  * 09:00 Welcome/Introduction
  * 10:00-lunch: Discussion of all topics, prioritization, and formation of work groups. 
 
* Afternoon
  * Discussion of afternoon plans (30 minutes)

## Day 3: Tuesday (kitchen helper: Eugen, Tjeerd)
* Morning
  * Continue in WG 
* Afternoon
  * Discussion of afternoon plans (30 minutes)

## Day 4: Wednesday (kitchen helpers: ? ?)
* Morning
  * Discussion of all topics and formation of work groups. 
* Result discussion:

* Afternoon
  * Discussion of afternoon plans (30 minutes)
  * 18:00 Wrap up for the day


## Day 5: Thursday(kitchen helper: ? and ?)
         

## Day 6: Friday - Outing 
* Morning

## Day 7: Saturday (kitchen helper: ? and ?)
* Morning: wrap-up and departure


## Handling of modifications
- add support for protein terminal modifications? https://github.com/OpenMS/OpenMS/issues/1913

# Summary
## WG 1: 
## WG ROpenMS:

Status:
We tested the new R library "reticulate" and found it very useful to applying pyopenms tools within R. Future developments of reticulate might improve the speed.
See https://github.com/OpenMS/OpenMS/pull/4055 for example

Outlook:
Properly integrate pyROpenMS ;) into build system to test if integration works
and evaluate if an independent R package can be build form it (including tests, etc.).
Potentially with documentation to get it into bioconductor. (e.g., how the scikit-learn team did it)

## WG 3: 
ID:
A) CopyConstructor for IdentificationData to include in Feature- and ConsensusXML (quantification) 

Done
TODO: Tests to be added. 


B) SQLite database for IdentificationData.

DB Structure - table for each member. 
Mapping columns for n x m mappings (e.g. ParentMolecule (ParentMoleculeGrouping, ParentMolecule, ParentMoleculeGroup)) 
e.g. ORM (e.g. https://github.com/fnc12/sqlite_orm)
OMSFile.h
OMSFile.cpp 

Function store, load:
Done: Able to create a database structure using the store function.
https://github.com/jpfeuffer/OpenMS/tree/feature/omsfile
OMSFile.h
OMSFile.cpp 
OMSFile_test.cpp (Creates a database which can be used for validation and as a template for the DB structure)

Next steps:

Add DB structure file to SCHEMAS

Add store functionality: Write IdentificationData into the database - similar to TransistionPQPFile. 

Add load functionality

Check if all the referencing of database entries work as expected. 

