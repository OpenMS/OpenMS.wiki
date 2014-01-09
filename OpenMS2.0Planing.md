
== OpenMS 2.0 Planning ==

This page should be used to compile a list of features for OpenMS 2.0. Specific discussion on the named features will be placed in separate sub pages:

[[TitleIndex(OpenMS2.0Planing/)]]

=== Remove inheritance from std container classes ===

Like discussed on the mailing list and in ticket #184 we generally agreed that a public inheritance from std containers is bad practice and should be removed. As this removal forces us to change the interface of some of the KERNEL classes we should use this chance to rethink some of the existing KERNEL classes and redefine the interface in a more convenient way ... 

Additionally we need to rethink the implementation of the OpenMS string as it is derived from std::string. Please see #448 for discussions on a new OpenMS String.

=== Using C++11 features ===

As OpenMS 2.0 will introduce drastic changes we could use this chance to incorporate C++ 11 features (if possible and beneficial).
Remember that VS2012 (v11) with (full) C++11 support was released in January 2012. Beware that VS2008 will still be around for a very long time - transition is usually very slow.
Support for different features of C++11 can be checked here http://wiki.apache.org/stdcxx/C++0xCompilerSupport


=== Support of Qt 5.0 ===

The Qt project currently plans to release Qt 5.0 in Sep 2012, so we could think about supporting also this backend (exclusively) with OpenMS 2.0.

=== Complete removal of GSL code === 

As discussed earlier using the GSL is still a bit problematic due to its GPL license.

=== Restructure the library ===

Currently OpenMS contains a mixture of mature and experimental code. We should rethink the way of integrating code into OpenMS to have a kind of stable core and non-stable incubation part, where new ideas can be developed but are definitely recognizable as novel and maybe untested code. 

=== Remove contrib for non win development ===

Most UNIX based OSs provide all libraries needed to compile OpenMS, we therefore should think about linking directly against the system libraries (and dev packages). This would also ease the integration of OpenMS in package managing systems. 

=== Switch to BSD like license ===

To ease the usage of OpenMS in commercial products we consider switching the license. See subpage for details.


== Discussion points from Retreat 2012 == 

A short summary of the Discussion on the OpenMS retreat about 2.0

TODO list:
 * remove DPeak and DRichpeak
 * keep RichPeak or not ?
  * remove inheritance of RichPeak from MetaInfoInterface and add as member
 * get rid of PeakIndex.h for 2.0

Core classes
 * Feature:  only store bounding boxes any more from now on?
 * SpectrumPeaks / ChromatogramPeaks
  * only 2 methods:  getPos / getIntensity

RangeManager
 * Might be better to take RangeManager out of the actual feature, consensus, experiment etc. classes as 
   * there are so many ways how to calculate ranges for different maps (e.g. take mz range from MS1 only? from MS2 too? what about scan types? Feature ranges of centroids? Convex Hull? etc.
   * change at map need to manually call updateRanges which in the past led to many hard to debug errors (e.g. FeatureLinkerQT, hasmap etc.)
   * current interface led to many manual range calculations for different use cases rendering its current purpose questionable
 * Cleaner solution would provide external range calculation functions (e.g. static functions or helper classes) for each map type
 * Sometimes ranges need to be updated before certain algorithms run correctly which yields non-const methods which otherwise would be const
 * minor disadvantage: users would manually have to keep range information after boundary calculation if it needs to be reused


Access Interfaces
 * iterator that gives back std::pair<double, double> (Position, Intensity)
 * alternative proposal: use 2 std::vector<double>
  * both are valid makes no real difference 
  * all filters should take 2 iterators (pair) or 3 iterators (2 x std::vector)


 * MSExperiment: MS n is difficult (we have survey and fragment spectra) -> how do we store the lineage
  * is the MSExperiment a collection of Spectra and chromatograms or is more?  -> store lineage in MS^n and chromatograms graph => look into mzML how this is implemented there
  * MSExperiment should implement two different interfaces: one for Spectra access and one for metadata access (and chrom access of course)

