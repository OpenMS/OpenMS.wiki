Some ideas for a possible MSExperiment Interface/Implementations

We should give access to the spectra / chromatograms themselves and the meta
data seperately. The meta data may be easy to load and store in memory whereas
the actual data may not be stored in memory. Thus we could have 2 different
interfaces (or merge them into one).

Also we might want to retain some useful functions like RTBegin / areaBegin. 

What about the sorting functions for specrta / chromatograms?

### Lazy Loading prep
One important thing to consider is that this interface should allow lazy
loading.  One question here is responsibility once a pointer/reference is given
out to a caller - is the MSExperiment responsible to track what happens with
this or is it the responsibility of the caller?

For const-functions, lazy loading will be easier, but what if the
caller would like to modify the spectrum? How would this work, would the caller
be responsible to store the modified version of the spectrum somewhere?

### Example Code

    class MSExperimentSettingsInterface
    {
    public:
      SpectrumSettingsIterator beginSpectrumSettings();
      SpectrumSettingsIterator endSpectrumSettings();

      ConstSpectrumSettingsIterator beginSpectrumSettings() const;
      ConstSpectrumSettingsIterator endSpectrumSettings() const;
 
      ChromatogramSettingsIterator beginChromatogramSettings();
      ChromatogramSettingsIterator endChromatogramSettings();

      ConstChromatogramSettingsIterator beginChromatogramsSettings() const;
      ConstChromatogramSettingsIterator endChromatogramsSettings() const;

      // this should be the same as nr of chromatograms / spectra ... maybe unnecessary?
      Size getNumberOfSpectraSettings() const;
      Size getNumberOfChromatogramsSettings() const;

      // do we want direct access or only iterators?
      SpectrumSettingsType& getSpectrumSetting(Size pos);
      const SpectrumSettingsType& getSpectrumSetting(Size pos) const;

      ChromatogramSettingsType& getChromatogramSetting(Size pos);
      const ChromatogramSettingsType& getChromatogramSetting(Size pos) const;

    };

    class MSExperimentReaderInterface
    {
    public:
      //SpectraIterator beginSpectra();
      //SpectraIterator endSpectra();

      ConstSpectraIterator beginSpectra() const;
      ConstSpectraIterator endSpectra() const;
 
      //ChromatogramIterator beginChromatograms();
      //ChromatogramIterator endChromatograms();

      ConstChromatogramIterator beginChromatograms() const;
      ConstChromatogramIterator endChromatograms() const;

      Size getNumberOfSpectra() const;
      Size getNumberOfChromatograms() const;

      // maybe have some find methods here to retrieve a spectrum by its string-id
      Size find(const std::string& id) const;

      // do we want direct access or only iterators?
      // do we want to give back Pointers (std::shared_ptr / boost shared_ptr) or references?
      // direct access would allow to select a random spectrum based on some of the
      // meta information, e.g. one could use the spectrum/chrom settings to select
      // a spectrum and then selectively load this one spectrum/chrom.
                                                                      i
      //SpectrumType& getSpectrum(Size pos);
      const SpectrumType& getSpectrum(Size pos) const;

      //ChromatogramType& getChromatogram(Size pos);
      const ChromatogramType& getChromatogram(Size pos) const;
    };

    class MSExperimentWriterInterface
    {
    public:
      // function to add a Spectrum / chromatogram
      void appendSpectrum(SpectrumType& spectrum, bool write_through=false)
      void appendChromatogram(ChromatogramType& chromatogram, bool write_through=false)
      void flush(); // write all cached data to disk
    };

    class MSExperiment :
      public MSExperimentReaderInterface, 
      public MSExperimentWriterInterface, 
      public MSExperimentSettingsInterface
    {
    };