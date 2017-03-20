# OpenMS Developer Meeting 2017 near Lisbon

## OpenMS Dissemination and Advertising Strategy
- Analyze results of OpenMS 'calling home'
- Presence at all key conferences
- Tutorials
- Social media

## OpenMS Usability and UIs
- OpenMS is still heavily criticized for its lack of (good) UI
- What are our options?

## Workflow Integration
- which features of TOPPAS are not yet supported by KNIME, how could they be added? (e.g. adding user-defined PTMs, easy wrapping of tools via GenericWrapper)
- continue integration of TOPPView as a node (or more general, add Viewer extension point)
- Complete deprecation of TOPPAS
- Improved support for Galaxy
- KNIME integration - improve, extend, advertize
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
 - ion mobility data

## Versioning and storage of workflows
- Reproducible workflows with KNIME (Version controlled - able to go back to old versions!)
- Work with the KNIME team to make this happen - perhaps in the context of containerization of workflows?

## QT5 Hackathon
- finishing https://github.com/OpenMS/OpenMS/tree/feature/qt5
- see also https://github.com/OpenMS/OpenMS/issues/2241

## Small molecule internal data structures
- continue work on https://github.com/OpenMS/OpenMS/pull/1659

## Protein Quantification results to `mzTab` output
- continue work on https://github.com/OpenMS/OpenMS/issues/1443
- During the 2016 retreat Julianus, Mathias and Lars discussed the necessary data structure changes.

## Handling of modifications
- representation of amino acid-specific terminal mods: assign them to the terminus or to the amino acid? (see https://github.com/OpenMS/OpenMS/pull/2254#issuecomment-257292297)
- add support for protein terminal modifications? https://github.com/OpenMS/OpenMS/issues/1913
- prioritising of mods searched only by mass. Causes problems when adding new mods with similar masses to ModsDB. (update tests to wrong solutions, when we actually know the ground truth? remove conflicting new mods from ModsDB?)
- ModDB (https://github.com/OpenMS/OpenMS/issues/2421)

## Removing all links/data to Sourceforge
- Move remaining important data to GitHub, FTP, build archive or web server
- Mailing List must stay?

## Hackathon
- TopPerc hackathon? Number 1 requested feature of all time
- discuss/close/fix current PRs and Issues

## Adoption of C++11/14/etc.
- how does the situation look now? (see https://github.com/OpenMS/OpenMS/issues/980)

## Synchronize with SeqAn
- OpenMS still requires SeqAn 1.4 (C++11), but SeqAn 2.x is shipped via homebrew et al.


## Review and improve scoring scheme and FDR calculations for Cross-Linking tools

## Guidance on tool/algorithm alternatives
- if there are multiple TOPP tools etc. for a task (e.g. FeatureFinders, MapAligners, FeatureLinkers), how can we make it easier for users to pick the best on for their case?
- see https://github.com/OpenMS/OpenMS/issues/2424


## Our new Website -- improve wording/categories?
- see #2413

## Doc fixing session
- Make sure the most up to date version of docs shows up in Google search
- starting with TOPP tools; have docs reviewed by 'external' developers (write down what is missing/misleading)
- in a second round, the maintainers fix their docs according to suggestions
- reviewers verify that problems were addressed
- if you find something already, add it here: https://github.com/OpenMS/OpenMS/issues/2441
- Documentation and video tutorials