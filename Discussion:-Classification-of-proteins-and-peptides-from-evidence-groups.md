### Peptides (aka PeptideHit):
1. Unique
1. Non-discriminating
1. Discriminating (note that a peptide might be discriminating while shared between protein in a indistinguishable group)

### Proteins (aka ProteinHit):
1. Conclusive (have at least one unqiue peptide)
1. Indistinguishable (have the same peptides and at least one discriminating peptide)
1. Ambiguity member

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