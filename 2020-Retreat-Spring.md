# Virtual OpenMS developer meeting 2020
Post-attendance survey: https://de.surveymonkey.com/r/denbi-course?sc=cibi&id=000268

Room F122 9 - 17 Uhr

## How OpenMS can make a difference.

* Integration into public repositories (current problems and updates)
* Integration into large-scale mass spec processing facilities
* Developer and user outreach
* User interfaces
* Cutting-edge science and algorithms

## Internal affairs 

### Further integration of new ID data structure
* see https://github.com/OpenMS/OpenMS/projects/29

### Release 2.6
* has to be very soon
* what to include (check Milestone issues + maybe more)
* small hackathon for one day?
* bigger announcement this time

* Deprecate (remove even better) super old/redundant stuff like ERPairFinder, MRMPairFinder, SpecLibCreator) see issue #4570
* Zip implicit outputs if multiple, or use CTD prefixes?, see #4404 and others
* Prefix parameters for CTD #4527


### Interfacing with other languages
* Python: https://github.com/OpenMS/OpenMS/issues/4800
* C#: for real-time processing (Kyowon will present very shortly)
* R: Quick status report GSOC (Oliver, Timo)?

### Metabolomics (Suggestions):
* Breakout group/Hackathon - identification data structure integration (e.g. AccurateMassSearch)
* Breakout group/Hackathon - MzTab-M integration
  * Plan: How to proceed (featureXML, consensusXML)
  * Ideas: How to deal with data structure changes  

### OpenMS live/RT/...:
* Short presentation on iAPI and current state of real-time processing
* Talk about integration in official OpenMS
* Decide what to expose in a first release
 
### Misc
  * Ongoing Projects
  * Possible improvements
  * "TODOs" to bring OpenMS to the next level 
  * VIP+ wish-list

# Schedule
## Day 1: Monday
* 9 am: short presentations
* 11 am: general discussion, future of OpenMS 
* 12 am: lunch
* 1-3 pm: organizational stuff
* 3-5 pm:
  * Metabolomics MzTab-M breakout group (Oliver, Fabian)
  * OpenMS 2.6 Release preparation (Timo, Julianus, Eugen)
  * OpenMS webpage (Tjeerd & Leon & Sam & Kyowon & Kim, nextflow, nf-core, command line, bioconda, docker, Galaxy)
    1. Ideas: Static image(s) or animated gif(s) (cool!) of the command line and pyOpenMS in action
    2. Slider with different workflow systems "OpenMS anywhere"
* MzTab-M breakout group
  *  https://github.com/OpenMS/OpenMS/projects/33
* People not available:
  * Fabian, Timo: 1-3 pm
  * Jihyung, Kyowon: 1-2pm

## Day 2: Tuesday
* 09:00 Short recap of what was done yesterday
* 09:30-12:00: Discussion of leftover Milestone and critical issues and distribution of them for Release. First hackathon on them.
* 01:00-02:00: VIP+ grant with Sam, Chris and...
* 14:30-16:00: new ID data structure/file format discussion (Hendrik, ...?)
  * See [Google Doc](https://docs.google.com/document/d/1LkMGiM_KpZgGEJFnennyw_eKL7_2RpCUXq4EfIlWTjA/edit?usp=sharing)
* People not available:
  * Timo: 4 pm, OpenMS related (11 - 11:30 am, 3 pm - 4 pm)
  * Oliver: 10:30 - 11:30; 13:00 - 14:30
  * Jihyung, Kyowon, Sam: 2-2:40 pm
  * Tjeerd: 9:00 - 17:00


## Day 3: Wednesday
* 10 am: Galaxy integration
* 4 pm: RT presentation
* People not available:
  * Jihyung, Kyowon: 2-2:40 pm
  * Julianus: 11:00-11:30 am, 15:00-16:00 pm (GSOC with Chris, maybe we can choose one)
  * Leon: 15:00-16:00, 17:30 - 18:30 (HLA meetings)
  * Oliver: 13:00 - 14:30 (SSBI)
  * Sam: 15:00 - 16:30 (PT appt)
  * Tjeerd: 11:30 - 13:00

## Day 4: Thursday
Pool Party @ Fabian? (What about food stuff? Can also ask for other days e.g. because weather)
  * head of at 2 pm
* People not available:
  * Kyowon: 12-1:00pm

## Day 5: Friday
* 12:00-13:00 Douglas discussion about his projects (metabolomics FDR)
* People not available:
  * SSBI Exam (Kim, Oliver): 9:00 - 17:00
  * Leon away


