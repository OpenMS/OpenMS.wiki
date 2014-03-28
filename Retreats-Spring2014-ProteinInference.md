# Protein inference discussion (Hendrik, Lars, George, Canan, Xiao, Rabia, Jens)

## Protocol
* Knut explains Xiaos project: We want to implement a bayesain appraoch that takes into account not only peptide ID lists but additional information from the MS1 map. He mentions PIA (Bochum)
* Hendrik: we would need a good protein inference in OpenMS now. Mentions Fido which is a C++ library with MIT license and could go into contrib.
* Lars: mentions the Huang He comprison paper (1) (Knut adds Claasens paper). He thinks ProteonProhet would be a standard to beat and nice to have (1) T. Huang and Z. He, Bioinformatics vol. 28 no. 22 (2012) 2956 doi:10.1093/bioinformatics/bts540
* George: Mayu from Claasen is more for FDR not protein inference
* Jens: Proteoypicity has to be on the whole genome. Also in the implementation it would be nice to have a container that encapsulates all evidence for a ProteinID so other approaches could use it.
* All: We discussed getting a possible "good" real data set. People should talk to experimental partners whether they could provide protein sets (antibodies?. commericla prtoeins (form synthesized peptides)? )

## Action items
* Hendrik will look at possible integration of Fido into OpenMS contrib.
* Evaluation pipeline will be coordinated between Freiburg (Lars) and Berlin (Xiao) with KNIME/Galaxy
* Think about integrating quantitation information, when having a SILAC epxeriment.
* Think about aopying the consenus ID approach (possible MSc thesis)
* Look at what MaxQuant does

## Questions
* who do we go about pepXML? (Fido, ProteinProhet, Jens (dnmso) still need it)
 - pepXML(generated from peptideProphet) doesn't go through external/TPP_ProteinProhet in TOPPAS 
 - pepXML(converted by IDfileconverter) can not be processed in PeptideProphet (OpenMS-ms-general mailing list Feb 12)
 - 
