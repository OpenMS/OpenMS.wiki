# OpenMS Developer Meeting 2017 near Lisbon

## Final Wrap-up 2017:

KNIME node generation (Alex)
* Get rid of code generation and switch to NodeSetFactory
* Generates nodes dynamically (CTD -> restart KNIME)
* Backward compatible, old nodes are marked as deprecated
* Transition period: you can have both
* Follow-up: How to integrate the node generation into the build process

Cross-link scoring (Eugen)
* Correlation with distance deviations
* Distance constraints (know the linker length, protein side-chains flexible),
* Try to predict, do not know the ground truth,
* Which features are most successful,
* Follow-up: Look at more crystal structures, gold standard set (human annotated),
Manual annotation: Johannes maybe (Has he annotated the LRRK2 dataset?),
Come up with composite score, look at individual peaks, design a different score,
Go for solvent-accessible surface (Use Rosetta, SASA, class),
Determine optimal cross-link threshold in code (Median of max score),


Work on Cross-Link visualization and FDR(Lukas)
* Finish up FDR calculation tool in OpenMS,
* Calculate the CA-CA distances of mapped cross-links

Combine OpenMS Cross-Linking with Rosetta (Hamed)
* How to combine the build system of Rosetta and OpenMS (Hamed),
* Rosetta: Power of Modeling,
* OpenMS: Power of Cross-Linking,
* Structure modeling with homology modeling,
* Sweden prototypes Javacode for modeling (Dinosaur..)

Improved detection of low-intensity features:
* Timo's Tool for prefiltering did remove low-intensity dimethyl pairs (needs more work)
* Pull request: Update of FeatureFinder Multiplex,


* Comet and Percolator. Xtandem gives the same result as Andromeda in MaxQuant (Feature selection),
MzTab should export quantitative information, no more mzQuantML (adoption non-existent),
Shortcut MzTab export from ProteinQuantifier



Website restructuring (especially the training stuff) (Julianus, Marc)
* Add new people,
* Agency for Website: Plugin subscription ended, wordpress, everything broke, Publications do not work,
* Setting up fractionated workflow (for example in Serum samples),
* A majority of experiments are fractionated


* Fabian:

Switch to Coin-OR for decharging,
Include negative decharging (Helsinki wants to use OpenMS),
Should the tool be split?,
Follow-up: Stephen Neumann, Helmholtz center in Munich. Common standard in adducts. MetaboliteAdductSomething tool


Small molecule integration (Oliver Alka)
* Small molecule hit into PeptideIdentification class
* Ultimately: End up in MzTab, visualization in KNIME,
* First: Write out in mzML, then: write into SQLight database,
* SQlite in KNIME is easy


* Chris:

Christopher and Chris discussed Peptide Indexer (Result of Bachelor thesis),
Required SeqAN2, required C++11, required Python 3 (something like that),
Peptide Indexer now uses FM index instead of suffix tree,
Metaproteomics: FASTA file gets big,
IO dominates,
No full tolerant searches with mismatches,
OpenMs in general has too many tools (people are overwhelmed by the sheer number of tools),
One Page cheat sheet: Small description of what tools are supposed to do,
Most users use ten or twenty tools,

Qt 5 migration (Chris, Timo, Hendrik):
* Timo's branch had problems Windows
* TOPPView works now 
* start with Qt 5.4
* Hendrik is working on refactoring of FeatureFinderIdentification
* Hendrik will work on Mascot Qt5 adaption


Work on comet adapter (Leon),
* Go through the list of parameters, decide which to use and which not to use,
* Merged Mathias PercolatorAdapter with CometAdapter,



* Timo:

Use Percolator for Protein-Protein Cross-Link,
Contact Lukas Kaell,
What has Lukas Kaell published on Cross-Linking so far?


* Small topics:

User meeting. When you meet them, tell them,
Especially in Halle,
Presence in key conference,
Someone going to HUPO (Dublin) (Collides with GCB in Tübingen, September) / Metabolomics society?, 
Someone going to DGMS?,
Developer hotel: Host guest groups a couple of days in Tübingen, Good to get people start developing new tools),
Video conference: Fix small issues ,
Workflow Doctor: Offer groups initial help (Materials, send someone over)
C++11/14,
Sacrifice PyOpenMS for Python 2.7 on Windows,
RedHat uses GCC 4.4,
Features: Lambdas, auto, initializers




## Day 1: Sunday 26.03.2017
* Arrival

## Day 2: Monday (kitchen helper: Alexander and Julianus, Chris B.)
* Morning
  * 10:00 Welcome/Introduction
  * 10:10-lunch: Discussion of all topics, priorization and formation of work groups. 

   * WG 1: SeqAn 2.x integration (Chris, Chris, Knut): 
   * WG 2: Experimental design and fractionated data (MSc Arbeit?) later
   * WG 3: Small molecules/Decharger (Marc, Oliver, Timo, Fabian)
   * WG 4: KNIME dynamic nodes (Julianus, Alex)
   * WG 5: QT5 (Henrik, Timo, Julianus)
   * WG 6: Comet/Percolator adapter (Lars,Leon)
   * WG 7: X linking scoring (Eugen, Tjeerd, Lukas)
 
* Afternoon
  * Discussion of afternoon plans (30 minutes)
  *
  * 18:00 Wrap up for the day

ES of WG1: We have to decide, whether we stay with SeqAn 1.x or move to 2.x. Pro's: Complete AA-alphabet, better string indices (FM is broken in 1.x). Con's: different Fasta-API (file extension limitations, e.g. does not read .tmp) --> cannot rely on patch of seqan in the contrib-folder (in case seqan-package is installed) -> official seqan patch required first; reading index takes longer than search, the effort does not seem to be worth while; enforces C++11, i.e. VS2015, thus dropping Python 2.7 on Win; --> wait for SeqAn3?

ES of WG2: Implemented base classes for dynamic node generation into the GKN base plugin (DynamicGenericNodeSetFactory).
Have to think about deprecation of old "undynamic" nodes since they do not have the same factory now -> Showing up twice.

ES of WG3: 
Integration of small molecules. IdXML - extend PeptideIdentification with SmallMoleculeHit. Later pass to Proteinidentification or CompoundIdentification dependent on Hit-type (PeptideHit/SmallMoleculeHit). Right now structuring of class files (SmallMoleculeHit, CompoundIdentification) (see [#1659](https://github.com/OpenMS/OpenMS/pull/1659)).

Building the Decharger for Windows using COINOR is failing. Currently looking into why.

ES of WG4: Got it to work. Thinking about how to load then old workflows (its now different factory classes).

ES of WG5: not yet started.

ES of WG6: Comet adapter PR #2478 nearly ready for merge. Beta testing on Bruker data and comparison to MQ. For percolator we are waiting for `TopPerc` #2482 from Mathias.

ES of WG7: Made a script to compute distances between residues within PDB structure that were
reported to be cross-linked by OpenProXL. Deviations of this distance from usual linker lengths are penalized.
Next: Correlation distance penalty with scores.

## Day 3: Tuesday (Eugen, Lukas, Leon)
* Morning
  * Continue in WG 
* Afternoon
  * Discussion of afternoon plans (30 minutes)
  * 18:00 Wrap up for the day

ES of WG2: Fixed bugs in base classes. Made it compatible with the old project structure by searching for the old "ctds" recursively. Allows deprecation of the old nodes without needing binaries twice. Cosmetic changes (icons, color, categories). First steps towards reanimating the Demangler classes and writing an mzML importer with jmzml.

ES of WG3: Integration of small molecules. Today worked on the visualisation of XIC in Knime - worked on the the structure of chromatograms from the FeatureFinderMetabo (MSChromatogram). The idea is to write the chromatograms into sqMassFile for easier visualisation.

## Day 4: Wednesday OUTING? Maybe small session afterwards. Depends.

## Day 5: Thursday (kitchen helpers: Leon, Timo, and Lars)
* Morning
  * Discussion of all topics and formation of work groups. 
* Result discussion:

* Afternoon
  * Discussion of afternoon plans (30 minutes)
  * 18:00 Wrap up for the day

## Day 6: Friday (kitchen helper: ? and ?)
* Morning
  * Wrap up
* Noonish
  * Vacation premises


## OpenMS Dissemination and Advertising Strategy
- Prepare and advertise OpenMS User Meeting 2017
- Analyze results of OpenMS 'calling home' - can we create an animation of that for the midterm review? (Knut: Svenja should be able to do that. We need all the logfiles, Timo: have slides with inital analysis)
- Presence at all key conferences
- Tutorials
- Social media
  - TODO: tweet about dev. retreat, post on researchgate
- OpenMS 'Developer Hotel' and 'Workflow Doctor' (on site visit or video conference for implementing OpenMS in a lab)

## Keep core functionality up-to-date
- Metabolomics
  - Complete ID solution including FDR estimation
  - Fix FeaFiMetabo glitches
  - Adduct grouping
- Proteomics
  - Better protein inference solution as default
  - More convenient SWATH solution
  - Search engine? For HLA peptides?
- Cross-Linking
  - Get OpenProXL out and improve scoring, speed, and FDR estimate
  - Discuss alternative FDR computation methods (like being performed in MS-GF+)
  - Discuss evaluation methods of cross-link identifications (metrics?)
  - Streamline workflow: from raw data to mapped linkers (KNIME workflow vs scripting)
  - Quantitation

## Revisit ProteomeDiscoverer and CompoundDiscoverer
- Is that worth the effort? How many users?

## OpenMS Usability and UIs
- OpenMS is still heavily criticised for its lack of (good) UI
- What are our options?

## Workflow Integration
- which features of TOPPAS are not yet supported by KNIME, how could they be added? (e.g., adding user-defined PTMs, easy wrapping of tools via GenericWrapper)
- continue integration of TOPPView as a node (or more general, add Viewer extension point)
- Complete deprecation of TOPPAS
- Improved support for Galaxy
- KNIME integration - improve, extend, advertise
  - Currently SeqAn and OpenMS automatically generate code for each node
  - The code generation is a complex build step and makes debugging more difficult
  - A solution to this problem are NodeSetFactories
  - Our goal: Create a NodeSetFactory and a code base to read Common Tool Description files from a directory and generate KNIME nodes dynamically on startup
  - Could also make versioning easier, because the NodeSetFactory could read nodes from multiple directories or a node could even decide at runtime which executable to run

## Discuss and finalize supported OS/compiler/version matrix
- what do we need for CI
- what for nightly builds
- what to release (reactivate linux packages?)
- related to migration to a new C++ standard 

## Support for new data types and more advanced experimental designs
- classical fractionated data
See https://docs.google.com/spreadsheets/d/10MLI_Wy2OLjOQXdKd7448z4Vn-ZyYE2nYwokgTXlUEs/edit?usp=sharing for a tabular separated file and resolved questions.
- ion mobility data
Not covered in discussions

## Versioning and storage of workflows
- Reproducible workflows with KNIME (Version controlled - able to go back to old versions!)
- Work with the KNIME team to make this happen - perhaps in the context of containerization of workflows?

## QT5 Hackathon
- finishing https://github.com/OpenMS/OpenMS/tree/feature/qt5
- see also https://github.com/OpenMS/OpenMS/issues/2241
Significant progress on windows. 
Some quirks in TOPPAS remain and the MascotAdapterOnline

## Small molecule internal data structures
- continue work on https://github.com/OpenMS/OpenMS/pull/1659
Work was continued but will require more time.

## Protein Quantification results to `mzTab` output
- continue work on https://github.com/OpenMS/OpenMS/issues/1443
- During the 2016 retreat Julianus, Mathias and Lars discussed the necessary data structure changes.
Timo will try to allocate some time on PSI meeting to work on mzTab.

## Handling of modifications
- representation of amino acid-specific terminal mods: assign them to the terminus or to the amino acid? (see https://github.com/OpenMS/OpenMS/pull/2254#issuecomment-257292297)
- add support for protein terminal modifications? https://github.com/OpenMS/OpenMS/issues/1913
- prioritising of mods searched only by mass. Causes problems when adding new mods with similar masses to ModsDB. (update tests to wrong solutions, when we actually know the ground truth? remove conflicting new mods from ModsDB?)
- ModDB (https://github.com/OpenMS/OpenMS/issues/2421)

## Removing all links/data to Sourceforge
- Move remaining important data to GitHub, FTP, build archive or web server
- Mailing List must stay?
- Migration from sourceforge - what to do with information in https://sourceforge.net/p/open-ms/wiki/Home/

Done:
- Created backup and removed old webpage as its WP instance got hacked recently
- Created redirects to new webpage

## Hackathon
- TopPerc hackathon? Number 1 requested feature of all time (really ;)?) 
- discuss/close/fix current PRs and Issues
- https://github.com/mwalzer/OpenMS/tree/fix/TOPPerc
- https://github.com/percolator/percolator/releases
More progress by Mathias.
Inclusion of binaries still to be done.

## Adoption of C++11/14/etc.
- how does the situation look now? (see https://github.com/OpenMS/OpenMS/issues/980)
All agreed that we need to increase the C++ version. For now, the most viable option
is an increase to C++11. Efforts will be synchronized with build matrix overhaul so developers get multi platform feedback. 

## Synchronize with SeqAn
- OpenMS still requires SeqAn 1.4 (C++11), but SeqAn 2.x is shipped via homebrew et al. -> Christopher will adapt OpenMS to SeqAn 2.X
Currently no urgent need for SeqAn 2.X and still some issues that need to be resolved on SeqAn side.

## Review and improve scoring scheme and FDR calculations for Cross-Linking tools
Progress by Tjeers on juding score importance.

## Guidance on tool/algorithm alternatives
- if there are multiple TOPP tools etc. for a task (e.g. FeatureFinders, MapAligners, FeatureLinkers), how can we make it easier for users to pick the best on for their case?
- see https://github.com/OpenMS/OpenMS/issues/2424
No time found to adress this important issue.

## Our new Website -- improve wording/categories?
- see https://github.com/OpenMS/OpenMS/issues/2413
Some improvments by Marc.

## Doc fixing session
- Make sure the most up to date version of docs shows up in Google search
Needs to be done! Still 1.9 as top hit.
- starting with TOPP tools; have docs reviewed by 'external' developers (write down what is missing/misleading)
Some issues have been started to improve paramters and description of the top used tools.
- in a second round, the maintainers fix their docs according to suggestions
- reviewers verify that problems were addressed
- if you find something already, add it here: https://github.com/OpenMS/OpenMS/issues/2441
- Documentation and video tutorials

# Schedule:
We propose a relatively fixed schedule of discussion and coding sessions. The details will be filled in as we go along based on above list.
In general we propose:
* Breakfast
* 09:00-12:00 : Work session (except for 2 people for the kitchen team helping from 11 on)
* 12:00-14:00 : Lunch break
* 13:00-18:30 : Afternoon session 
* Evening: Social time, drinking, leisure coding, etc. (no commits > 1.1 promille)

## Day 1: Sunday 26.03.2017
* Arrival

## Day 2: Monday (kitchen helper: Alexander and Julianus, Chris B.)
* Morning
  * 10:00 Welcome/Introduction
  * 10:10-lunch: Discussion of all topics, priorization and formation of work groups. 

WG 1: SeqAn 2.x integration (Chris, Chris, Knut)
WG 2: Experimental design and fractionated data (MSc Arbeit)
WG 3:
  
* Afternoon
  * Discussion of afternoon plans (30 minutes)
  *
  * 18:00 Wrap up for the day

## Day 3: Tuesday OUTING? Maybe small session afterwards. Depends.

## Day 4: Wednesday
* Morning
  * Discussion of all topics and formation of work groups. 
  * 
* Afternoon
  * Discussion of afternoon plans (30 minutes)
  * 18:00 Wrap up for the day

## Day 5: Thursday (Leon and ?)
* Morning
  * Discussion of all topics and formation of work groups. 
* Result discussion:

* Afternoon
  * Discussion of afternoon plans (30 minutes)
  * 18:00 Wrap up for the day

## Day 6: Friday (kitchen helper: ? and ?)
* Morning
  * Wrap up
* Noonish
  * Vacation premises


***


# Wrap-up of OpenMS Developer Meeting 2016 UK
  * Create a complete PRIDE submission with OpenMS (using complete `mzIdentML`) (issue: [#1655](https://github.com/OpenMS/OpenMS/issues/1655))
**PRIDE submissions are now possible. One feature missing: The case of fractionated data that is searched together, giving one mzid derived from multiple mzMLs, is not covered.**
  * How to generate a complete `mzTab` with quantitative results from ProteinQuantifier (issue: [#1443](https://github.com/OpenMS/OpenMS/issues/1443))
**MzTab provides everything. What needs to be done: store in ProteinQuantifier. Finish on retreat?**
  * new data structures for protein / compound identification and quantification (related to the two points above: complete `mzid` and complete `mzTab`, also see https://github.com/OpenMS/OpenMS/pull/1659 for a proposal for small molecule data we need to track)
**No work on small molecule representation done in the last year. Finish on retreat?**
  * Quantitative workflows with experimental design
**IMHO, still major downside of OpenMS. KNIME JS prototype, mzTab?. Decide early on retreat!**
  * Proper mass recalibration (MS1 and MS2) and estimation of calibration function
**Chris implemented a tool**
* Migration issues:
  * Evaluate how well `idXML` can be replaced with `mzid` as the main format for ID data in OpenMS (related issues: [#1671](https://github.com/OpenMS/OpenMS/issues/1671), problems: we need to support small molecules, awkward format if created by hand)
**Nice progress. Small molecules still not supported by standard.**
  * Migrate OpenMS to C++11/14/17 (issue: [#980](https://github.com/OpenMS/OpenMS/issues/980))
**Compilers are stabilizing for C++11 so worth to consider the update.**
  * Migrate OpenMS to Qt5
**WIP - see above**
  * Move to SeqAn 2.1 (issue: [#1313](https://github.com/OpenMS/OpenMS/issues/1313); see also [#1824](https://github.com/OpenMS/OpenMS/issues/1824))
**WIP**
  * tool for the conversion of TOPPAS and KNIME workflows (issue: [#1865](https://github.com/OpenMS/OpenMS/issues/1865))
**No progress.**

* Building and testing:
  * New workflow tests? (issue: [#1827](https://github.com/OpenMS/OpenMS/issues/1827))
**1-2gb data limit, package data with KNIME workflow (how), relative paths, test nodes, need to test how this plays with updates**
  * Define build matrix (e.g. compilers, platforms, when [PR, nightly, release] to run which tests [WF, coverage, packaging] etc.) for new Jenkins builds
**WIP**
  * Automated docker images (e.g. directly via Jenkins)?
**WIP**
* Releases:
  * Modularization of OpenMS
**(library yes, not sensible on tool level because of inter-tool format dependencies. Maybe folders and dynamicnodesetfactory to solve versioning issue)**
  * Semantic versioning

  * Tracking of de.NBI user statistics
**done**

* Other topics:
  * What happened to the proposed changes to the kernel discussed at the Izmir meeting (e.g., represent spectra/chromatograms as two double vectors rather than vectors of 2D points)?
**good idea but quite some work - really faster if m/z and intensity queried?**
  * AASequence/ResidueDB/ModificationsDB/ResidueModification performance and thread safety issues
  * Tighter semantics integration (CV in enzymesdb style replacement for customary metadata tags, related to workflows with experimental design and #1716,#1409,#1468,...)
  * new QC terms for PTXQC (Chris and Mathias)
  * Combining identifications from different search engines (issue: [#1823](https://github.com/OpenMS/OpenMS/issues/1823))


