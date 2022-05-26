Currently OpenMS lacks some internal representation of protein groups and associated meta information.
As this topic also involves data formats like mzIdentML and mzTab some discussion might be needed.
Aim of this wiki page is to document the current state and possible implementations.

For reference see e.g. http://www.biomedcentral.com/1471-2105/13/288

### Peptides (aka PeptideHit):
1. Unique (peptide that is not shared)
1. Non-discriminating (peptides shared between groups)
1. Discriminating (peptides shared only in a group)
![peptide hits](http://www.biomedcentral.com/content/figures/1471-2105-13-288-1.jpg)

current datastructures:
```
  class OPENMS_DLLAPI PeptideHit :
    public MetaInfoInterface
  {
    protected:
      AASequence sequence_;  
      double score_; /// the score of the peptide hit
      UInt rank_;    /// the position(rank) where the hit appeared in the hit list
      Int charge_;    /// the charge of the peptide
      std::vector<PeptideEvidence> peptide_evidences_;     /// information on the potential peptides observed through this PSM.
};
```
```
class OPENMS_DLLAPI PeptideEvidence
  {
protected:
    String accession_;
    Int start_;
    Int end_;
    char aa_before_;
    char aa_after_;
  };
```
Peptide status not implicitly known at identification time. PeptideIndexer could get us those. But question is whether this should be stored as part of the peptide rather than a part of the assembly/inference. Depending on the considered db sequences (i.e. PeptideIndexer input) the  peptide status is due to change.

Peptide structure in mzid for reference in brief:
There is a peptide, a db sequence and peptide evidences just linking these together. SpectrumIdentificationItems in a SpectrumIdentificationResult are the PSMs to one spectrum and reference a peptide and a peptide evidence. 

### Proteins (aka ProteinHit):
1. Conclusive (have at least one unqiue peptide)
1. Indistinguishable (have the same peptides and at least one discriminating peptide)
1. Ambiguity member (member of an ambiguity group)

current datastructures:
```
  class OPENMS_DLLAPI ProteinHit :
    public MetaInfoInterface
  {
    ...
    protected:
      float score_; //< the score of the protein hit
      UInt rank_; ///< the position(rank) where the hit appeared in the hit list
      String accession_; ///< the protein identifier
      String sequence_; ///< the amino acid sequence of the protein hit
      double coverage_; ///< coverage of the protein based upon the matched peptide sequences
  };
```

### Protein Group (aka ProteinGroup):
1. Conclusive (single conclusive protein)
1. Indistinguishable group (only indistinguishable proteins)
1. Ambigous group (member of an ambigous group share discriminating peptides but differ by non-disrciminating peptides)

current datastructures:
```
    struct OPENMS_DLLAPI ProteinGroup
    {
      /// Probability of this group
      double probability;
      /// Accessions of (indistinguishable) proteins that belong to the same group
      std::vector<String> accessions;
      ...
    };
```
A vector<PeptideEvidence> might be more appropriate than a vector<String> with accessions ?!

### ProteinIdentification:
current datastructure:
```
  class OPENMS_DLLAPI ProteinIdentification :
    public MetaInfoInterface
  {
    protected:
      String id_;
      String search_engine_;
      String search_engine_version_;
      SearchParameters search_parameters_;
      DateTime date_;

      String protein_score_type_;
      bool higher_score_better_;
      std::vector<ProteinHit> protein_hits_;
      std::vector<ProteinGroup> protein_groups_;
      /// Indistinguishable proteins: @p accessions[0] is "group leader", @p probability is meaningless
      std::vector<ProteinGroup> indistinguishable_proteins_;
      double protein_significance_threshold_;
    };
```
ProteinIdentification serves other than the name implies as a container for an identification 'run'. Such are strictly segregated in mzid and can be combined in one file and even be a mutual source for ProteinAmbiguityGroups (see below) by referencing. We probably wont have the luxury of referencing. 
Worse, if we'd have more than one ProteinIdentification with ProteinGroups, this connection will be lost in mzid, as there may be several identification runs (SpectrumIdentificationLists) but only one ProteinDetectionList.
___
For reference, here what is representable in mzid:
We have list of ProteinAmbiguityGroups, where each PAG can be either represent one protein or several. A protein (correctly called protein detection hypothesis) has peptide evidences referenced and can and should define the peptide hypothesis (see Peptides section). Same goes for the PAG.

### Possible implementation path:
Solution: store information in meta values using CV terms where possible. For our problems, so far only ProteinGroup needs this information. ProteinGroup must therefor be extended first:

* Add MetaInfoInterface to ProteinGroup
* Remove indistinguishable_proteins_ from ProteinIdentification
* Meta value in ProteinGroup (CV term?) used to determine type of group
* Fix all dependencies

Some cv terms available:
```
[Term]
id: MS:1001127
name: peptide sharing details
def: "Accessions Containing Sequence - Accessions for each protein containing this peptide." [PSI:PI]
is_a: MS:1001105 ! peptide result details

[Term]
id: MS:1001363
name: peptide unique to one protein
def: "A peptide matching only one." [PSI:PI]
is_a: MS:1001127 ! peptide sharing details

[Term]
id: MS:1001175
name: peptide shared in multiple proteins
def: "A peptide matching multiple proteins." [PSI:PI]
is_a: MS:1001127 ! peptide sharing details

[Term]
id: MS:1002213
name: PAnalyzer:conclusive protein
def: "A protein identified by at least one unique (distinct, discrete) peptide (peptides are considered different only if they can be distinguished by evidence in mass spectrum)." [PSI:PI]
xref: value-type:xsd\:string "The allowed value-type for this CV term."
is_a: MS:1001600 ! protein inference confidence category

[Term]
id: MS:1002214
name: PAnalyzer:indistinguishable protein
def: "A member of a group of proteins sharing all peptides that are exclusive to the group (peptides are considered different only if they can be distinguished by evidence in mass spectrum)." [PSI:PI]
xref: value-type:xsd\:string "The allowed value-type for this CV term."
is_a: MS:1001600 ! protein inference confidence category

[Term]
id: MS:1002215
name: PAnalyzer:non-conclusive protein
def: "A protein sharing all its matched peptides with either conclusive or indistinguishable proteins (peptides are considered different only if they can be distinguished by evidence in mass spectrum)." [PSI:PI]
xref: value-type:xsd\:string "The allowed value-type for this CV term."
is_a: MS:1001600 ! protein inference confidence category

[Term]
id: MS:1002216
name: PAnalyzer:ambiguous group member
def: "A protein sharing at least one peptide not matched to either conclusive or indistinguishable proteins (peptides are considered different only if they can be distinguished by evidence in mass spectrum)." [PSI:PI]
xref: value-type:xsd\:string "The allowed value-type for this CV term."
is_a: MS:1001600 ! protein inference confidence category

[Term]
id: MS:1002409
name: marginally distinguished protein
def: "Assigned to a non-leading protein that has some independent evidence to support its presence relative to the leading protein(s), e.g. the protein may have a unique peptide but not sufficient to be promoted as a leading protein of another group." [PSI:PI]
is_a: MS:1001101 ! protein group or subset relationship

a lot more in 'protein group or subset relationship'


```