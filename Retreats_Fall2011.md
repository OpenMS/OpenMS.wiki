== Retreat Berlin 09/2011 ==

=== General Agenda Items ===

==== Code quality ====
 * CCCC analysis of OpenMS http://page.mi.fu-berlin.de/aiche/cccc/cccc.html
 * we have linear to none comment amount growth! NTT about a comment offensive:
   * general seek-and-destroy of comment voids
   * use-of preamble (e.g. for makros used)
 * compatibility with C++11? Any new language features we should adopt/avoid?
 * TOPPBase needs kind of special attention (Warnings & Logger)
 * we should consider testbuildserver alternatives (prepare for discussion, I've prepared a list of alternatives:)
  * sismo
  * hudson
  * teamcity
  * cruisecontrol
 
 * jeder erzählt kurz was er macht (5-10 Folien) - das haben wir schleifen lassen
  * upcoming paper on...
  * Was wurde in OpenMS verbessert? Kleines Tutorial für die anderen?! e.g. TOPPAS

==== CONTRIB ====
 * Lizenzproblem
 * entfernen von ANDIMS/NETCDF und auslagern in externes tool  
 * brauchen wir Versions updates
 * fix der größten Problem (zb versions anforderungen sollten restriktiver sein als Release wise #188)
 * can we use the contrib from public repositories (MacPorts, HomeBrew, apt)

==== TOPP ====
  * Refactor some of the tools (-type!), decide on consistent names (SILACAnalyzer)
  * TOPPAS, TOPPAS-Paper
  * make recalibration tools usable
  * MASCOT-Adapter, use of API?
  * TTDs, KNIME
  * Interface: do not hand on Param objects to the algorithms in the library, TOPP tools should translate this
  * adapter für sequest os variante (http://noble.gs.washington.edu/proj/crux/)

==== Kernel ====
  * DPosition
  * directory structure

==== Release Schedule ====
  * next release: 1.9/1.10 or 2.0?
  * timing of 1.9?
  * 

==== Stand der Zusammenarbeiten ====
  * Schlüter, Huber, …: Art des  Projekts, neue Anforderungen etc
  * upcoming stuff (MARINA, …)
  * Superhirn branch
  * Python bindings branch
  * Corra?!
  * PWiz integration
  * Workflows: TOPPAS →  Knime; standalone TOPP in Knime
  * Formate: mzTab, mzQuantML, ...
  * Jeder sollte Informationen über seine Projekte zusammentragen (mind. 1 Folie)

==== OpenMS vs Welt: ====
  * Lizenzprobleme (MedicWave könnte Teillösungen haben (GSL, evtl Xerces, CoinMP??))
  * Der Klassiker: Feature Finder Ideen oder: How to beat MaxQuant
  * aktuelle Probleme:
   * TOPP -types: abschaffen? (siehe KNIME etc)
   * TRAC tickets
    * prioritize? Assign? (need incentive...)
  * was brauchen wir algorithmisch Neues?
   * MSE? SwathMS?
  * was muss verbessert werden?!
   * OMMSA / X!TAndem integration??
 * Einsatz von openBis (Tübingen wird es einsetzen)
 * Programmieren: eher weniger (ist meist ineffektiv) - zum Ideen skizzieren oder falls etwas wirklich sofort fertig werden muss

=== Detailed agenda === 

 * ...


=== Preparation ===

 * internet access for Tübingen guests
   * doesn't eduroam provides this already?
 * ...
