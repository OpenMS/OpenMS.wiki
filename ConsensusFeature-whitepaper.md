ConsensusFeature has originally been designed to model linked features from multiple feature maps.
In recent time and experience gained from development of other standard formats some limitations of the primary scope (label-free) have become aparent. OpenMS is moving from PSM and peptide centric workflows to include protein identification and quantification. In addition OpenMS will focus on more complex multi-run experimental designs (including e.g. fractions). These larger changes must be reflected in our internal structures. To minimize documentation overhead, ambiguities and implementation time as well as ensuring compatibility with existing standard formats these changes should be harmonized with concepts in mzTab and mzQuantML.

This whitepaper, when finished, should be used to describe the function and application of a potentially reworked ConsensusFeature. Until we are at the point it is used to discuss alternative designs.

ConsensusFeature outline prior to rework (stripped down to essential design e.g. iterators hidden):

```
   65   class OPENMS_DLLAPI ConsensusFeature :
   66     public BaseFeature
   67   {
   68 public:
   71     typedef std::set<FeatureHandle, FeatureHandle::IndexLess> HandleSetType;

  116     struct Ratio
  117     {
  146       double ratio_value_;
  147       String denominator_ref_;
  148       String numerator_ref_;
  149       std::vector<String> description_;
  150       //TODO ratio cv info
  151     };

  155     ConsensusFeature();
  159     ConsensusFeature(const ConsensusFeature& rhs);
  162     explicit ConsensusFeature(const BaseFeature& feature);
  170     ConsensusFeature(UInt64 map_index, const Peak2D& element, UInt64 element_index);
  178     ConsensusFeature(UInt64 map_index, const BaseFeature& element);

  194     void insert(const ConsensusFeature& cf);
  202     void insert(const FeatureHandle& handle);
  205     void insert(const HandleSetType& handle_set);
  213     void insert(UInt64 map_index, const Peak2D& element, UInt64 element_index);
  221     void insert(UInt64 map_index, const BaseFeature& element);
  224     const HandleSetType& getFeatures() const;

  229     DRange<2> getPositionRange() const;
  232     DRange<1> getIntensityRange() const;

  245     void computeConsensus();
  256     void computeMonoisotopicConsensus();
  271     void computeDechargeConsensus(const FeatureMap& fm, bool intensity_weighted_averaging = false);

  280     void addRatio(const Ratio& r);

  303     Size size() const;
  326 private:
  327     HandleSetType handles_;
  328     std::vector<Ratio> ratios_;
  330   };
  335 } // namespace OpenMS
```

Concept well supported by ConsensusFeature:

1. Quantification of assays (peptide level) with attached identification

Missing concepts not well supported by ConsensusFeature:

1. Quantification of proteins
1. Quantification of StudyVariables (mzTab jargon for grouped assays)

Taking a closer look at the source code it seems a bit unlikely that we are able to encode all this information in ConsensusMap + ConsensusFeature without bending the format too much.

It might potentially be a better idea to spent more work on mzQuantML and MSQuantitation.