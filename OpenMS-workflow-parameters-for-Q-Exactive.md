# FeatureFinderMultiplex

`charge = 1-5`

`isotopes_per_peptide = 3:6`

`RT typical`although described otherwise this seems to be an upper bound. At the moment (01/2018) 90s or higher semms to work fine for our Q-Exactive data, shorter RT typical leads to feature splitting of longer features, which is problematic for feature linking of unlabeled data 

`RT min = 3s`

`ìntensity cutoff = 1000`

`peptide similarity = 0.7` 

`averagine similarity =0.6` 

`averagine similarity scaling = 0.95` only relevant if knock-out option is selected (if lower, too many singlets will be reported)

`mz_tolerance = 10 ppm`
When `knock_out` detection is switched on, never use a tolerance below the accuracy of the machine.

`knock out = true` true for double/triple labelled data, false for label-free data

`missed cleavages = 3` 2 or 3 for dimethylation data, 0 for label free data

# IDMapper

`rt_tolerance = 20 sec` (about 1/2 of feature elution time) 
MF: 40s was good for me

`mz_tolerenace = 10 ppm`

`use centroided RT = false` 
MF: did not make a difference for me if true or false (with 40s and 10ppm)

`use centroided mz = true` 
MF: did not make a difference for me if true or false (with 40s and 10ppm)

`use subelements = true` use true for labelled data and false for label-free data

`annotate ids with subelement = true` use true for labelled data and false for label-free data


# XTandemAdapter
xtandem_executable: C:\tandem-for-OpenMS\Alanine

`missed_cleavages = 0` (if samples digested separately)

`precursor_mass_tolerance = 10 ppm`

`fragment_mass_tolerance = 20 ppm`

`no_isotope_error = true` 
(allow-isotope_error: no in older versions)

# MSGFplusAdapter

`isotope error range 0:0`when HighRes Precursor Mass Correector was used before search engine (already finds the correct position of the monoisotopic peak)

Care should be taken with `IDPosteriorErrorProbability` when using MSGF+ and in an ideal setting check for the fit.

Alternatively, PeptideProphet/iProphet (from the TPP) can be used (checking as well the fit) and then converting the pep.xml file to `.idxml` with `IDFileConverter` and filtering for an specific FDR with `IDFilter` using the PeptideProphet/iProphet minimum probability needed to achieve the maximum desired FDR. (The complete ROC values are written at the beginning of the pep.xml file)

# PeptideIndexer

`decoy_string = dec_`we agreed to generate all decoy databases with prefix: dec_

# FIDO adapter

`greedy group resolution = TRUE`

`group level= TRUE`

`Accuracy = STRICT (or left empty)`

# FalseDiscoveryRate

`q-value = true` in IDFilter afterwards select: `score pep = 0.01`and `score prot = 0.01`for publication 
