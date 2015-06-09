### Peptides (aka PeptideHit):
1. Unique
1. Non-discriminating
1. Discriminating (note that a peptide might be discriminating while shared between protein in a indistinguishable group)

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
```

### Proteins (aka ProteinHit):
1. Conclusive (have at least one unqiue peptide)
1. Indistinguishable (have the same peptides and at least one discriminating peptide)
1. Ambiguity member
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

current state:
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