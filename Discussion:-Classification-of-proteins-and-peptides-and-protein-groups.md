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

### ProteinIdentification:
current state:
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

### Possible implementation path:
Solution: store information in meta values using CV terms where possible. For our problems, so far only ProteinGroup needs this information. ProteinGroup must therefor be extended first:

* Add MetaInfoInterface to ProteinGroup
* Remove indistinguishable_proteins_ from ProteinIdentification
* Meta value in ProteinGroup (CV term?) used to determine type of group
* Fix all dependencies