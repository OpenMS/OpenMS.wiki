# Protein inference discussion (Hendrik, Lars, George, Canan, Xiao, Rabia, Jens)

## Protocol
* Knut explains Xiaos project: We want to implement a bayesain appraoch that takes into account not only peptide ID lists but additional information from the MS1 map. He mentions PIA (Bochum)
* Hendrik: we would need a good protein inference in OpenMS now. Mentions Fido which is a C++ library with MIT license and could go into contrib.
* Lars: mentions the Huang He comprison paper (Knut adds Claasens paper). He thinks ProteonProhet would be a standard to beat and nice to have. (T. Huang and Z. He, Bioinformatics vol. 28 no. 22 (2012) 2956)
* George: Mayu from Claasen is more for FDR not protein inference
* Jens: Proteoypicity has to be on the whole genome. Also in the implementation it would be nice to have a container that encapsulates all evidence for a ProteinID so other approaches could use it.
* All: We discussed getting a possible "good" real data set. People should talk to experimental partners whether they could provide protein sets (antibodies?. commericla prtoeins (form synthesized peptides)? )

## Action items
* Hendrik will look at possible integration of Fido into OpenMS contrib. 
* Evaluation pipeline will be coordinated between Freiburg (Lars) and Berlin (Xiao) using one dataset from Huang/He and a dataset from Freiburg. The PIA we will test in KNIME, ProteinProphet (with pepXML generated in OpenMS) in Galaxy.
* Look at what MaxQuant does => see [Martens' book](http://books.google.com.tr/books?id=A1gUPaf3xKcC&pg=PT184&dq=maxquant+protein+inference+martens&hl=tr&sa=X&ei=xII6U8e8B4TdtAaIu4DQDQ&ved=0CC0Q6AEwAA#v=onepage&q=maxquant%20protein%20inference%20martens&f=false)
* Comparison of Fido and ProteinProphet (Maybe Alexandra's previous work will be rechecked). 

## Questions
* how do we go about pepXML? (Fido, ProteinProhet, Jens (dnmso) still need it)
* pepXML(generated from peptideProphet) doesn't go through external/TPP_ProteinProhet in TOPPAS, problem with absolut paths in pep.xml files. 
* pepXML(converted by IDfileconverter) can not be processed in PeptideProphet (OpenMS-ms-general mailing list Feb 12)

## Misc
* Oliver might get data of whole protein measurements that could be combined with different fragmentation technologies (ETD, HCD, CID).
* Think about applying the consenus ID approach (possible MSc thesis)
* Think about integrating quantitation information, when having a labelled experiment. (Peptides originating from same protein expected to show similar fold changes.)
