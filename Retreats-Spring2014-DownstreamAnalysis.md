# General Idea

Some standard workflows (see image) using mzTab output of OpenMS using R/Python in KNIME/TOPPAS 

## Current issues:
* mzTab implementation incomplete/not based on newest version of mzTab standard
* mzTab conversion from idXML (done already), featureXML, cXML
* pyOpenMS API update
* experimental design (ED) representation required
  - current implementation/version of mzTab in OpenMS doesn't include ED section
  - use a simple csv format (similar to MaxQuant)
  - KNIME workflow/input mask to enter ED (problematic since it depends on KNIME)
* integration point of ED in OpenMS workflow (requires some work) or just at the point of downstream?
* TOPP-GenericWrapper node with: in:mzTab, in:ED, out:PDF
* KNIME-node (similar to TOPP-GenericWrapper)


## Some downstream packages:
* R: MSnbase (to read mzTab), MSstats (LF, MRM analysis), alfq (absolute LFQ)
* Python: pyprophet


