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



Summary
   * WG 1: QC (+QC for SWATH, proteomics / metabolomics) - Chris

   * WG 2: Cross-linking - Eugen
     - Scoring:
       - HCD works better than ETD or CID
       - mean of absolute MS2 ppm errors seems to be a useful metric for HCD fragmentation spectra
       - found a problem with the statistical logOccupancy / match-odds score: it is one of the most useful scores,
         but saturates to a maximal value too quickly
       - to reduce the number of possible candidates, we might try sequence tags
       - or make use of large candidate sets to compute score destributions per spectrum (compute p-value for 1st rank)

   * WG 3: ID data structure - Hendrik
   * WG 4: Documentation - Oliver
   * WG 5: Cloud infrastructure - Julianus
   * WG 6: KNIME - Alex

