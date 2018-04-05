**OpenMS use cases:**

* the merging of ID files from several ID runs and files
**will be implemented**
* how to check if data stored in ID structure is fit for the analysis (no type information?)
**for most use cases tools need to check**
* how to model protein inference over several runs?
**aggregate protein groups are supported,**
**no consideration of different runs in protein inference**
* feature / mass based ID, spectrum-based ID
* consensusID?
* IDConflictResolution in ConsensusXMLs?

**FAQ:**
* notion of identification run and parameters? how stored
**via processing steps and search parameters**
* how do we map between evidence? is other direction easily possible? how are then different runs / files handled?
**bottom up: from spectra to PSMs to peptides to proteins**
* meta values?
**supported by existing mechanism**
* enforce consistency? what may be empty? what may be unreferenced? is there read only stuff?
**only references to existing entries are allowed by design but parts (proteins / peptides etc.) may be empty if**
**not referenced/needed**

* how to integrate with quantitative data?
**part of feature/consensusmap **
**references to data queries (spectra, accurate mass) in features / consensus features**

**Unresolved/partially resolved questions:**
* What happens to protein identification / peptide identifications / peptidehit
**transition phase with conversion from/to new data structure and see if something breaks**
* how could transition to new structure look like? how much work?
**via conversion/parallel support until full transition**
* size and speed of data structure?
**basic benchmarking required**
* should the data structure be able to store multiple protein inference results?
**not sure if needed**

**Action Points:**
* do basic benchmarking
* try to integrate into a larger workflow with full export to mzTab (e.g., proteomicsLFQ that is WIP)
* create SQLite file format for data structure
* perform full integration and think about deprecation of old datastructures

<a href="https://ibb.co/bO0kcH"><img src="https://preview.ibb.co/jyEYWc/image.png" alt="image" border="0"></a>