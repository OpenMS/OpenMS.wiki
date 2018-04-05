# OpenMS Developer Meeting 2018 near Lisbon

# Key topics

* How OpenMS can make a difference.
  * Integration into public repositories (current problems and updates)
  * Integration into large-scale mass spec processing facilities
  * Developer and user outreach
  * User interfaces
  

ID datastructure:
[ID Datastructure Discussion](https://github.com/OpenMS/OpenMS/wiki/Retreat-2018---internal-data-structure-discussion)

## Update on the 2017 meeting - where are we now 
* KNIME node generation (Alex)
* Cross-link scoring (Eugen)
* Work on Cross-Link visualization and FDR
* Combine OpenMS Cross-Linking with Rosetta (Hamed)
* Improved detection of low-intensity features, FFM 2.0
* MzTab should export quantitative information
* Fractionated workflows
* Website restructuring (especially the training stuff) (Julianus, Marc)
* Qt 5 migration
* Support for RNA mass spec and unified ID data structure (Sam, Hendrik)
* Data structure metabolomics 
* Integration _de-novo_ identification proteomics/metabolomics (done)


* Small topics:
  - parameter names (knockout...)
  - state of QC
  - Cross-linking and combination with EV coupling
  - Bio.Tools registry - state of entries / documentation, etc.
  - state of checker.php
  - use conda for dependency installation: https://gist.github.com/cbielow/039481a4e38a35977da0121d7aed116e

TODO: Project plan in GitHub

## badly needed hackathons
  - support Protein-terminal modifications https://github.com/OpenMS/OpenMS/issues/1922

## Day 1: Sunday 01.04.2018
* Arrival

## Day 2: Monday (kitchen helper: X, Y)
* Morning
  * 10:00 Welcome/Introduction
  * 10:10-lunch: Discussion of all topics, prioritization and formation of work groups. 

   * WG 1: QC (+QC for SWATH, proteomics / metabolomics)
   * WG 2: Backward compatibility / Reproducibility
   * WG 3: Cross-linking
   * WG 4: ID data structure
   * WG 5: Documentation
   * WG 6: Cloud infrastructure
   * WG 7: KNIME
 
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


## Day 5: OUTING? Maybe small session afterward. Depends.
          Let's wait for the weather forecast... not looking good 
          right now...

## Day 6: Friday (kitchen helper: ? and ?)
* Morning
  * Wrap up
* Noonish
  * Vacation premises


## OpenMS Dissemination and Advertising Strategy
- Prepare and advertise OpenMS User Meeting 2018
- Presence at all key conferences
- Tutorials
- Social media
  - TODO: tweet about dev. retreat, post on researchgate
- OpenMS 'Developer Hotel' and 'Workflow Doctor' (on-site visit or video conference for implementing OpenMS in a lab)

## Keep core functionality up-to-date

## Revisit ProteomeDiscoverer and CompoundDiscoverer

## OpenMS Usability and UIs

## Workflow Integration

## Support for new data types and more advanced experimental designs

## Versioning and storage of workflows

## Small molecule internal data structures

## Handling of modifications
- add support for protein terminal modifications? https://github.com/OpenMS/OpenMS/issues/1913

## Guidance on tool/algorithm alternatives
- if there are multiple TOPP tools etc. for a task (e.g. FeatureFinders, MapAligners, FeatureLinkers), how can we make it easier for users to pick the best on for their case?
- see https://github.com/OpenMS/OpenMS/issues/2424
No time found to address this important issue.



# Summary
## WG 1: QC (+QC for SWATH, proteomics / metabolomics) - Chris

QC support only for single-tool solutions 
  - LFQ (available soon)
  - OpenSWATHWorkflow (for proteomics and metabolomics)
  - any upcoming STS
  
Implementations of QC metrics within Metric classes in ANALYSIS/QC/Metric<XY>.cpp, with a common interface
to be called/filled (structs) within the TOPP tool and written out as a single file.

Table of metrics (will be extended and augmented by group members):
 - NIST metrics (if applicable and sensible)
 - PTXQC metrics
 - QuaMeter metrics
 - +SWATH specific metrics

Output format (in order of current preference?):
  - sqliteDB (available, Douglas working on convenient interface)
  - mzTab (available, but semantically suboptimal for metabolomics), 
  - qcML2.0 (not available yet) 

Dev-Branch: https://github.com/OpenMS/OpenMS/tree/swathqc

Downstream analysis using QC data via:
 - custom scripts by user
 - multiQC-module (to be written)
 - KNIME?
 
 
## WG 2: Cross-linking - Eugen
### Scoring (Eugen, Tjeerd, Timo, Oliver K.):
* HCD works better than ETD or CID
* mean of absolute MS2 ppm errors seems to be a useful metric for HCD fragmentation spectra
* found a problem with the statistical logOccupancy / match-odds score: 
  it is one of the most useful scores,
  but saturates to a maximal value too quickly
* to reduce the number of possible candidates, we might try sequence tags
* or make use of large candidate sets to compute score destributions per spectrum
  (compute p-value for 1st rank)

### Complex Modeling (Hadeer, Eugen, Oliver K.):
* discussion and presentation of the proteomics and cross-linking MS pipeline
* new project idea 1: docking of dimeric complexes using (1) no data (control),
  (2) different numbers of evolutionary coupling distance restraints,
  (3) different numbers of cross-linking restraints, (4) a combination of ECs and XL restraints
* goals: (1) is there a number of restraints, where RMSD fit to known complex structures saturates?
  (2) does combining ECs and XLs improve the results?
* new project idea 2: simulate different types of cross-linkers
  (different target residues, different lengths),
  do complementary XLs improve the results?
* goal: collect evidence to convince lab people 
  to do multiple experiments with different cross-linking reagents
* Hadeer started simulating cross-links for the Marks et al. 2014 ECs database complexes

## WG 3: ID data structure - Hendrik, Sam, Timo, Julianus et al.

**OpenMS use cases:**

* the merging of ID files from several ID runs and files
* **will be implemented**

* how to check if data stored in ID structure is fit for the analysis (no type information?)
* **for most use cases tools need to check**

* how to model protein inference over several runs?
* **aggregate protein groups are supported,**
* **no consideration of different runs in protein inference**

* feature / mass based ID, spectrum-based ID

* consensusID?

* IDConflictResolution in ConsensusXMLs?

**FAQ:**
* notion of identification run and parameters? how stored
* **via processing steps and search parameters**

* how do we map between evidence? is other direction easily possible? how are then different runs / files handled?
* **bottom up: from spectra to PSMs to peptides to proteins**

* meta values?
* **supported by existing mechanism**

* enforce consistency? what may be empty? what may be unreferenced? is there read only stuff?
* **only references to existing entries are allowed by design but parts (proteins / peptides etc.) may be empty if**
* **not referenced/needed**

* how to integrate with quantitative data?
* **part of feature/consensusmap **
* **references to data queries (spectra, accurate mass) in features / consensus features**

**Unresolved/partially resolved questions:**

* What happens to protein identification / peptide identifications / peptidehit
* **transition phase with conversion from/to new data structure and see if something breaks**

* how could transition to new structure look like? how much work?
* **via conversion/parallel support until full transition**

* size and speed of data structure?
* **basic benchmarking required**

* should the data structure be able to store multiple protein inference results?
* **not sure if needed**

**Action Points:**
* do basic benchmarking
* try to integrate into a larger workflow with full export to mzTab (e.g., proteomicsLFQ that is WIP)
* create SQLite file format for data structure
* perform full integration and think about deprecation of old datastructures

<a href="https://ibb.co/bO0kcH"><img src="https://preview.ibb.co/jyEYWc/image.png" alt="image" border="0"></a>

## WG 4: Documentation - Oliver, Julianus 
    * Further extension of the OpenMS Developer Tutorial (Integration of Adapters) 
    * Links distributed over three pages (Short summary with links on every page (github, openms, sourceforge))

## WG 5: Cloud infrastructure - Julianus
     - We created a "slave" container with KNIME and an updatable OpenMS/GKN
     - Tested cluster execution with the SSH executor
     - Splitter/PortToFileTable node works with restrictions (has to be copied at some places since KNIME hides the FileStore)
     - Connection and workflow copying works.
     - Copying files does not work yet. They can not copy FileStores with multiple files. Easy to solve but new KNIME nightlies with this fix needed.
     - (Container can be used for Test Workflows. Lars will provide an LFQ, SILAC and TMT workflow with "smallish" data.)
     - Talk to Max Hanussek for getting SLURM or MOAB or TORQUE with containers as slaves on deNBI cloud. ElasiCluster?
## WG 6: KNIME - Alex
     - VersionedGenericKNIMENodes:
        - Nodes for which a newer version exists are marked as deprecated
        - For each version a separate category is created
        - Tested with OpenMS executables and a KNIME release
        - TODO: Have a custom setting for advanced users that makes older nodes turn up in the node repository
        - TODO: Node icons