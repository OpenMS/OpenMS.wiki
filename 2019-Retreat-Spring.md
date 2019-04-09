# OpenMS Developer Meeting 2019 in Belgrad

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

## Day 2: Monday (kitchen helper: X, Y)
* Morning
  * 09:00 Welcome/Introduction
  * 10:00-lunch: Discussion of all topics, prioritization, and formation of work groups. 

   * WG 1: 
   * WG 2: 
   * WG 3: 
   * WG 4: 
 
* Afternoon
  * Discussion of afternoon plans (30 minutes)
  * 18:00 Wrap up for the day

## Day 3: Tuesday
* Morning
  * Continue in WG 
* Afternoon
  * Discussion of afternoon plans (30 minutes)
  * 18:00 Wrap up for the day

## Day 4: Wednesday (kitchen helpers: )
* Morning
  * Discussion of all topics and formation of work groups. 
* Result discussion:

* Afternoon
  * Discussion of afternoon plans (30 minutes)
  * 18:00 Wrap up for the day


## Day 5: OUTING? 
          Let's wait for the weather forecast... not looking good 
          right now...

## Day 6: Friday (kitchen helper: ? and ?)
* Morning

## Day 7: Friday (kitchen helper: ? and ?)
* Morning: wrap-up and departure


## Handling of modifications
- add support for protein terminal modifications? https://github.com/OpenMS/OpenMS/issues/1913

# Summary
## WG 1: ID:
---- 
A) CopyConstructor for IdentificationData to include in Feature- and ConsensusXML (quantification).
----
B) SQLite database for IdentificationData.
DB Structure - table for each member. 
Mapping columns for n x m mappings (e.g. ParentMolecule (ParentMoleculeGrouping, ParentMolecule, ParentMoleculeGroup)) 
e.g. ORM (e.g. https://github.com/fnc12/sqlite_orm)
OMSFile.h
OMSFile.cpp 

## WG 2:
## WG 3: 

* how to integrate with quantitative data?
* **part of feature/consensusmap **
* **references to data queries (spectra, accurate mass) in features / consensus features**

