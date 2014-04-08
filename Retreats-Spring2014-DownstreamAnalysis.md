# General Idea

Some standard workflows (see image) using mzTab output of OpenMS using R/Python in KNIME/TOPPAS 

## Solved issues:
* incorporate arbitrary R scripts into a TOPP and/or TOPPAS pipeline (see https://github.com/OpenMS/OpenMS/pull/794), via the new GenericWrapper(Rscript_generic), e.g. in: mzTab + experimental design ==> out:PDF

## Current issues:
* mzTab implementation incomplete/not based on newest version of mzTab standard
* mzTab conversion from idXML (done already), featureXML, cXML
* pyOpenMS API update
* experimental design (ED) representation required
  - current implementation/version of mzTab in OpenMS doesn't include ED section
  - use a simple csv format (similar to MaxQuant)
  - KNIME workflow/input mask to enter ED (problematic since it depends on KNIME)
* integration point of ED in OpenMS workflow (requires some work) or just at the point of downstream?
* KNIME-node (similar to TOPP-GenericWrapper)


## Some downstream packages:
* R: MSnbase (to read mzTab), MSstats (LF, MRM analysis), alfq (absolute LFQ)
* Python: pyprophet


### Example: Label-free shotgun data analysis with MSstats

The mzTab example file is here: https://gist.github.com/hendrikweisser/abcd22d8e27620bdc88a

```
library(MSstats.daily) # tested with version 2.1.6 (2014-03-25)
library(MSnbase)

base.dir <- "/directory/for/input/and/output"
mztab <- file.path(base.dir, "results.mzTab")

data <- readMzTabData(mztab, "PEP")
## due to a bug in MSnbase, currently (2014-03-28) only data from the first
## 9 samples is read - when that gets fixed, "design" needs to be adapted!
design <- data.frame(IsotopeLabelType="L", Condition=rep(1:3, each=3),
                     BioReplicate=1, Run=1:ncol(exprs(data)),
                     row.names=colnames(exprs(data)))
pData(data) <- design

trans.data <- transformMSnSetToMSstats(ProteinName="accession",
                                       PeptideSequence="sequence",
                                       IsotopeLabelType="IsotopeLabelType",
                                       Bioreplicate="BioReplicate",
                                       Run="Run", Condition="Condition",
                                       data=data)
proc <- dataProcess(trans.data)

## plots for quality control:
dataProcessPlots(proc, "ProfilePlot", featureName="Peptide",
                 address=file.path(base.dir, "MSstats_"))
dataProcessPlots(proc, "QCPlot", address=file.path(base.dir, "MSstats_"))
dataProcessPlots(proc, "ConditionPlot",
                 address=file.path(base.dir, "MSstats_"))

## compare conditions 1 (10-fold dilution) and 3 (2-fold dilution):
compare <- matrix(c(-1, 0, 1), nrow=1)
rownames(compare) <- "10fold-2fold"
result <- groupComparison(compare, proc, labeled=FALSE)
groupComparisonPlots(result$ComparisonResult, "VolcanoPlot", FCcutoff=2,
                     text.size=2, address=file.path(base.dir, "MSstats_"))

## protein quantification:
quant <- quantification(proc, "Group")
```


