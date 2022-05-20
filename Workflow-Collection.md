These workflows are **not actively maintained** but might be helpful as a starting point or if you get them to run.
Expect minor and major differences in parameter names and/or input/output files with current versions of OpenMS (and its corresponding KNIME plugin)

For downloading the workflows, please follow the links and press **[Download ZIP]**.

### Misc

* [generates shuffled target-decoy database, 26/09/2015](https://gist.github.com/lars20070/ee494fc836dcf4a224d7)

    Workflow for the generation of target-decoy databases. Protein sequences from the input target fasta database are shuffled and appended as decoys. These decoys sequences are denoted by a prefix `dec_`. Databases of this form are being used in all of the workflows below.

* [Quality Control workflow, 4/11/2015](https://gist.github.com/lars20070/37288f4f1ea7ecb6bba9)

    Workflow for the generation of a [`qcML`](https://code.google.com/p/qcml/) report. Required inputs are `mzML` as well as `idXML` and `featureXML` from a previous OpenMS analysis.

### Sciex, TripleTOF 6600

*  **label free quantification, Sciex TripleTOF 6600 (centroid mode), 11/01/2017** [toppas](https://gist.github.com/lars20070/df277c86691e1851f24542f3cb8af7e3) [knwf](https://gateway.ipfs.io/ipfs/QmbiiLEUzXkUPArAFRX4GuFp5ZNAcgUseHKGdJfSnVh47h)

    Workflow for the analysis of label free data.

* **peptide feature detection, Sciex TripleTOF 6600 (centroid mode), 9/01/2017** [toppas](https://gist.github.com/lars20070/abd40e1d35c1b2abfc7f0f90902e1eca) [knwf](https://gateway.ipfs.io/ipfs/QmSP6jH5iHxa91hLeGz9iGoe8d6Kcv8FJL3RrRWh7f5KAF)

    Workflow for the detection of individual peptide features in centroided spectra. It can be used as a component in a complete label-free workflow.

* **peptide feature detection, Sciex TripleTOF 6600 (profile mode), 7/01/2017** [toppas](https://gist.github.com/lars20070/c5719b437e2291f1ac4d7c3600a4459e) [knwf](https://gateway.ipfs.io/ipfs/Qmf9zV1sHbMrZUQ8FKjPvg8dxqXFpGJCVY8cHMv2aLSmtV)

    Workflow for the detection of individual peptide features in profile spectra. It can be used as a component in a complete label-free workflow.

* **SILAC Lys8 Arg10 labelled peptide quantification, Sciex TripleTOF 6600 (profile mode), 7/01/2017** [toppas](https://gist.github.com/lars20070/c053b11f8223b639f6e22f710599e6a2) [knwf](https://gateway.ipfs.io/ipfs/QmU8qArg4spspAZN3EeWgij69ivhhjbjPvKSvotjJDMo8W)

    Workflow for the detection of peptide feature pairs in SILAC data. It can be used as a component in a complete SILAC workflow.

### Thermo, LTQ Orbitrap XL

*  **label free quantification, Thermo LTQ Orbitrap XL (profile mode), 26/01/2017** [toppas](https://gist.github.com/lars20070/7be588a46b2d823ff8b84544e9f21108) [knwf](https://gateway.ipfs.io/ipfs/QmVbYLFDA1wQPu2V8XYJwRy4Y6NRnyxZ33itStkiYBc2xx)

    Workflow for the analysis of label free data.

*  [Leu3 labelled quantification, Thermo LTQ Orbitrap XL (profile mode), 27/06/2016](https://gist.github.com/lars20070/ec53334327752358fe46a158a2677fe1)

    Workflow for the analysis of Leucine D3 labelled data, Unimod #262 [1,2]. For species which are Lysine and Argine autoptroph but Leucine auxotroph, such as yeast.

    [1] Nilse, L. et al. (2016). Yeast membrane proteomics using leucine metabolic labelling: Bioinformatic data processing and exemplary application to the ER-intramembrane protease Ypf1. Biochimica Et Biophysica Acta, 1864(10), 1363–1371. http://doi.org/10.1016/j.bbapap.2016.07.002

    [2] Data available at PRIDE [PXD003052](http://www.ebi.ac.uk/pride/archive/projects/PXD003052)

### Thermo, Orbitrap Velos

* [iTRAQ 4-plex quantification, Thermo Orbitrap Velos, 16/11/2015](https://gist.github.com/lars20070/69d0eb25861c528ab838)

    Workflow for the analysis of iTRAQ 4-plex labelled data [3,4].

    [3] Subbannayya, Y. et al. (2015). Identification of differentially expressed serum proteins in gastric adenocarcinoma. Journal of Proteomics, 127(Pt A), 80–88. http://doi.org/10.1016/j.jprot.2015.04.021

    [4] Data available at PRIDE [PXD001265](http://www.ebi.ac.uk/pride/archive/projects/PXD001265)

* [Quality Control workflow, Thermo Orbitrap Velos, 6/11/2015](https://gist.github.com/lars20070/710934016cc4ee0c6f48)

    Workflow for the generation of a [`qcML`](https://code.google.com/p/qcml/) report requiring `mzML` as input.

### Thermo, Q Exactive

* [label free quantification, MS-GF+ search engine, Thermo Q Exactive, 15/10/2015](https://gist.github.com/lars20070/aacf8eea5f198cd9600a)

    Workflow for the analysis of label free data.

* [label free quantification, Mascot search engine, Thermo Q Exactive, 23/07/2017](https://gist.github.com/lars20070/9aaa2c7f22d7e5c8d4050d03ec0e8402)

    Workflow for the analysis of label free data.

* [label free quantification with multiple fractions, Thermo Q Exactive, 16/10/2015](https://gist.github.com/lars20070/c32229e5bcddd9c8f215)

    Workflow for the analysis of label free data with four fractions for each sample.

* [SILAC Arg6 Lys6 labelled quantification, Thermo Q Exactive, 26/11/2015](https://gist.github.com/lars20070/8cd08e82b9e835e4093d)

    Workflow for the analysis of SILAC laballed data, Arg6 and Lys6.

* [SILAC Lys4/Arg6 Lys8/Arg10 labelled quantification, Thermo Q Exactive, 11/08/2017](https://gist.github.com/lars20070/76bddba65291c51c4e19132da7cac43e)

    Workflow for the analysis of triple SILAC laballed data, Lys4/Arg6 and Lys8/Arg10.

* [double dimethyl labelled quantification, Thermo Q Exactive, 07/07/2015](https://gist.github.com/lars20070/ec8437364315aeb61a86)

    Workflow for the analysis of double dimethyl labelled data, +28 Da and +34 Da.

* [triple dimethyl labelled quantification, Thermo Q Exactive, 15/11/2015](https://gist.github.com/lars20070/99a71a76d135b9aaa681)

    Workflow for the analysis of triple dimethyl laballed data, +28 Da, +32Da and +36 Da.

* [TAILS protease analysis (double dimethyl labelling), Thermo Q Exactive, 9/06/2016](https://gist.github.com/lars20070/a3f80737e89af02d260ddb86108531cb)

    Workflow for the analysis of Terminal Amine Isotope Labeling of Substrates (TAILS) data [5,6].

    [5] Lai, Z. W. et al. (2016). Formalin-Fixed, Paraffin-Embedded Tissues as a Robust Source for the Profiling of Native and Protease-Generated Protein Amino Termini. Molecular & Cellular Proteomics, 15(6), mcp.O115.056515–2213. http://doi.org/10.1074/mcp.O115.056515

    [6] Data available at PRIDE [PXD002847](http://www.ebi.ac.uk/pride/archive/projects/PXD002847)

* [TAILS protease analysis (double dimethyl labelling), Thermo Q Exactive, 26/10/2017](https://gist.github.com/lars20070/cbd9caa108c2a098b64540b86587ebd7)

    Workflow for the analysis of Terminal Amine Isotope Labeling of Substrates (TAILS) data (double dimethyl labelling i.e. +32Da and +36 Da).

* [TAILS protease analysis (triple dimethyl labelling), Thermo Q Exactive, 20/07/2017](https://gist.github.com/lars20070/bd6053505da949c2cc2a603e97552c63)

    Workflow for the analysis of Terminal Amine Isotope Labeling of Substrates (TAILS) data (triple dimethyl labelling i.e. +28 Da, +32Da and +36 Da).

* [XTandem search, Thermo Q Exactive, 26/11/2018](https://gist.github.com/lars20070/4dba1cf3658a141aa3e3895f84295659)

  simple XTandem ID workflow

***

### Legacy workflows from the old website (openms.de)

* [label-free_JPR_1.10.toppas](https://gist.github.com/mwalzer/08ed94363220ade93e6fc286cfe2af96)

* [Ecoli_Identification.toppas](https://gist.github.com/mwalzer/9d19088a900a3039b0dc1664ba3d2112)

* [BSA_Quantitation.toppas](https://gist.github.com/mwalzer/aa71d7eceac90c470f901d2ad4b3c355)

* [MetaboliteQuantitationPipeline.toppas](https://gist.github.com/mwalzer/5f81a6f646e4ccbe5a7e92e36f81b8db)

* [FFM_DNA_heteroconjugates.toppas](https://gist.github.com/mwalzer/413c73e6213b6a509d8b70b4019e56d3)

* [peakpicker_tutorial.toppas](https://gist.github.com/mwalzer/a0aa4fca46e12793ca5bce4ceabe7565)

* [Labelfree_Quant_and_ID_mzTab.toppas](https://gist.github.com/mwalzer/87dc96b207c1e70ecc4436a75fcb55ce)