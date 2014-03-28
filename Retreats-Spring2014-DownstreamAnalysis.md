# General Idea

Some standard workflows (see image) using mzTab output of OpenMS using R/Python in KNIME/TOPPAS 

## Current issues:
*  mzTab incomplete
* mzTab conversion from idXML (done already), featureXML, cXML
* pyOpenMS API update
* experimental design (ED) representation required 
  - use a simple csv format (similar to MaxQuant)
  - KNIME workflow/input mask to enter ED (problematic since it depends on KNIME)
* integration point of ED in OpenMS workflow (requires some work) or just at the point of downstream?
* TOPP-GenericWrapper node with: in:mzTab, in:ED, out:PDF
* KNIME-node (similar to TOPP-GenericWrapper)


## Some downstream packages:
* R: MSmBase (to read mzTab), msStats (LF, MRM analysis), alfq (absolute LFQ)
* Python: pyprophet


