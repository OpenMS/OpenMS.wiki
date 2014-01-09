= Retreat Results = 

== TOPP/TOPPAS/TOPPVIEW ==

=== TOPPtools Doku ===
 * Überschriften einführen
 * Nicht-Standardausgabeformate (mzML, featureXML, …) nochmal genauer spezifizieren
 * Parameter-Section einfacher/schneller verfügbar machen (nicht auf komplette Klassenbeschreibung gehen); direkter Link?
 * template (als statisches HTML in FAQ) für TOPP docu einführen: 
   - was MUSS, ist optional
   - checker.php erweitern (tags für einzelne TOPP docu sections: e.g. @synopsis@, @algorithm_details@, @parameter_details@, @publication@, @TOPP_pipeline_neighbors@, ..., @algorithm_details_NA@, ...)
 * TOPPAS docu: link auf workflow collection auf neuer homepage

== Website ==
 * Sammeln von TOPPAS workflows
 * Developer können Workflows hochladen, keine TOPP binaries (lizenz und sicherheitsproblem)
 * Forum, Wiki (?) um Workflows vorzuschlagen, zu diskutieren etc.

== Allgemein ==
 * Liste an Tools nicht festcodiert, sondern ausgelagert in XML (einfacher zu erweitern;)
 * TOPPView benutzt TOPPAS-Canvas zum ausführen von TOPP tools; "Apply TOPP tool" wird abgeschafft (doppelte Maintenance, [Timo])
 * Vereinheitlichung Interface Tool/Pipeline aufruf, Ergebnis View in  TOPPView TOPPAS 

 * Workflows von Lars auf Webseite packen.

== TOPPAS ==

 * TOPPAS-Knoten mit checkpoint-fähigkeit("run from here" - speicherlösung? persistenz-option)
 * Notifizierungs Topptool erstellen (einfacher: TOPPlog-Schlagworte für mailer-cronjob???)
 * Sammlung von TOPPView/TOPPAS-tipps aufstellen 
 * TOPPAS für TOPPTool-progress fit machen (eigener LOG_STREAM dafür?! könnte man in Datei pipen und diese auf ändernungen überwachen) 
 * eigenes Log-Window für jeden Knoten, bzw ein Button am Knoten der nur den Output dieses tools im log-window anzeigt.
 * hübschere TOPPAS-Knoten

== Simulator ==

 * SILAC labeler
 * Maschinen spezifische "Digitalisierung" des Signals
 * Vestal TOF 2009

== !WrapUp ==

=== Todo ===

 * Doku Textexporter (Hendrik)
 * Doxygen: Auf/zuklappbare Bereiche für Parameter? (Erhan)
 * TOPPAS / TOPPView
   * TOPPAS mit 2 P
   * TOPPAS Workflows + Doku + Beispieldaten (Lars)
   * Pipeline vergleichen mit der von Marcel (Lars)
   * Pipeline view und execution in TOPPView (Timo)
   * Break/Checkpoints in pipeline. Knoten, Kanten?  (?)
   * Alle TOPPAS user fleissig Rückmeldung geben!
   * Tips und Tutorials (auch slides) für TOPPAS und TOPPView nutzbar für user-meetings(?)
   * TOPPAS für TOPPTool-progress fit machen (Chris)
   * Log-windows für jeden Knoten (Mathias)
   * Design in TOPPAS - Farbe von Kanten etc. (?)

 * !SequestAdapter wenn interface noch aktuell (Sandro), evtl CRUX als Alternative!

 * Nonlinear retention time alignment (?)

 * Verarbeitung von großen Rohdaten (Masterarbeit)

 * FeatureXML - gelöst

 * Quality control für id (Steinmann in Sydney fragen, hat so ein tool)

 * Einbau - Auslieferung von Id-software OMSSA, Xtandem!
   * Unter Windows ganz einfach via installer
   * Unter mac checken ob als pkg vorhanden (Stefan)
   * Linux user schlau genug zum installieren, oder packages vorbauen und anbieten

=== Open Responsibilities ===

see RetreatPreparation
