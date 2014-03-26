# Protein inference discussion (Hendrik, Lars, George, Canan, Xiao, Rabia, Jens)

## Protocol:
* Knut explains Xiaos project: We want to implement a bayesain appraoch that takes into account not only peptide ID lists but additional information from the MS1 map. He mentions PIA (Bochum)
* Hendrik: we would need a good protein inference in OpenMS now. Mentions Fido which is a C++ library with MIT license and could go into contrib.
* Lars: mentions the Huang, He comprison paper (Knut adds Claasens paper). He thinks ProteonProhet would be a standard to beat and nice to have
* George: Mayu from Claasen is more for FDR not protein inference
* Jens: Proteoypicity has to be on the whole genome. Also in the implementation it would be nice to have a container that encapsulates all evidence for a ProteinID so other approaches could use it.

## Action items
* Hendrik will look at possible integration of Fido into OpenMS contrib.
* Evaluation pipe
Integrate into Evaluation
Integrate quantitation information
Think about labelfree vs labelled, integrate
Can you do sth. like consensus ID?
maxquant inference?


Questions:
who do we go about pepXML? (pylo, ProteinProhet, Jens (dnmso), mzIdent? )



