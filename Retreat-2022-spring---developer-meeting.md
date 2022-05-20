# OpenMS developer meeting 2022

**Monitoring for funding agency:**
https://de.surveymonkey.com/r/denbi-course?sc=cibi&id=000340

## How OpenMS can make a difference.

* Integration into public repositories and integration into large-scale mass spec processing facilities (quantms workflow)
* Developer and user outreach (community manager)
* User interfaces (refactoring by C. Bielow)
* Cutting-edge science and algorithms (all)

## Training sessions
* Comp MS and OpenMS introduction (done)
* OpenMS for beginners, **hackathon: Using GitHub, creating issues and PRs, interpreting the CI results**
* Spectrum identification for intermediate user, **hackathon: simple top-down identification engine, tag generation**
* Behind the curtain: OpenMS build system, automated testing, packaging and deployment, **hackathon: typical errors and how they are solved**

## Smaller topics of interest
* Efficient data layout - GSoC related discussions
* FeatureFinderIdentification problem with TIMS-ToF data (SLIM-Labeling) - Hendrik
* Clang format linting?

Potential additional hackathon:
* Speeding up the ID sqlite code
* OpenMS management tips - Julianus Timo 

## Topics related to Top-Down proteomics
* Finish merging FLASHDeconv into OpenMS - Kyowon Jihyung
* Discuss Proforma 2.0 - Ayesha Kyowon
* Discuss possible GUI for FLASHSuite - Timo Kyowon Jihyung
* Study how pytorch could be used in OpenMS - Kyowon Timo

## Internal affairs
* EOSS grant call
* VIP+ grant

## Training events
* General and in context of the CZI diversity grant
* CZI internships

Request half or full-day trainings at:
* HUPO Cancun 4th - 8th of December 2022 (Sam, request in progress)
* GCB 6th - 8th September 2022 (Timo, will check status)
* OpenMS (or CIBI? or ELIXIR?) user meeting? 2022 - wait until May?
* Cuba? ask Yasset (Timo will ask)
* Brasil? (Julianus checks it out)
* K-HUPO? (Kyuwon)
* ISCB Latin America 3-7 November, https://www.iscb.org/la2022-submissions/worktutsub, Deadline for submissions: July 30, 2022
* Axel/Efi contact individual metabolomics labs
* Olga May institute 2023 (Oliver)

later:
* ASMS June 4 - 8, 2023 Houston, Texas - later
* ISMB/ECCB 2023? - later

too late:
* ECCB August 2022? - too late?
* BOSC at ISMB 2022? (deadline was February)
* PSB Hawaii, January 3-7, 2023 (deadline was February)

### Release 3.0

### Metabolomics:
- Finishing the workflow. Resolving the remaining issue. 

# Schedule
## Day 1: Monday
* 9 am: short introduction (1-2 slides each participant)
* 9:30 am: Retreat related discussions. Outing, Food, Shopping spree, Zoom recordings etc.
* 11 am: Planning of the agenda for Tue, major topics and names assigned to them  
* 12 am: lunch (simple)
* 1-3 pm: training and hackathons part 1
* 3-5 pm: training and hackathons part 2
* 5:30 pm: wrap-up
* 6 pm: dinner (Tjeerd, Arslan, Efi)
* 8 pm-?: social coding

Recap:

Hendrik:
- pMultiQC bug squishing
- timsTOF waiting for data

Axel, Efi:
- FFMetaboIdent FDR discussions (linking, requantification), ideas: percolator method
- GNPSExport pyOpenMS wrapping + hackathon

Flash group:
- FLASHDeconv integration
- Wizard refactoring
- Packaging issue
- Mash suite

Eugen:
- ID session slide preparation
- issue triage

Tjeerd:
- shopping and cooking

Sam:
- WiFi Infrastructure
- CZI diversity grant outreach
- pyOpenMS wrapping, opened autowrap issues of missing features

Julianus:
- Jumper
- Tutorial preparation

Ayesha and Arslan:
- CompMS Tutorial attendance

Timo:
- CompMS Tutorial
- Jumper
- quantms

## Day 2: Tuesday
* 9 am Recap of what was done yesterday
* 12 am: lunch ()
* 4 pm: GitHub / CI talk (Julianus)
* 6 pm: dinner (Tjeerd, Oliver, Ayesha)

Breakout groups
1) Sam, Oliver, Julianus, Timo:
* VIP+ grant
* EOSS grant call

2) flash group (Kyowon, Jihyung, Ayesha)
* FLASHDeconv
* ProForma 2.0 

3) Axel, Efi, Arslan, Ayesha, Timo
* wrapping OpenMS to pyOpenMS
* Github tutorial

4) Axel, Ayesha, Kyowon, Timo, Efi
* FDR

5) Julianus, Hendrik
* ProteomicsLFQ/MultiQC

Afternoon breakout groups:
1) Shopping (Oliver, ...)

2) Top Down (all Top-Down people, Timo, Oliver)

3) Identification in OpenMS, Simple TopDown ID tool (Eugen, Koywon, Timo, Ayesha, Arslan)

## Day 3: Wednesday
outing

## Day 4: Thursday
* 9 am Recap of what was done yesterday
* 9:30 am Templates to assist GitHub users/automatization of releases, linting
* 10 am start of morning breakout groups
* 2 pm OpenMS 3.0 release and publication discussion 
* 3 pm start afternoon breakout groups
* 6 pm: dinner BBQ (Timo, Julianus)

Morning breakout groups/sessions:
* Search engine tutorial (reading and understanding the SimpleSearchEngine and associated algorithms code, Ayesha, Arslan)
* FLASH Wizard refactoring (Jihyung)
* Metabolomics high-throughput workflow (Efi, Axel): 
  * investigate properties of false positive features
  * metadata table generation for GNPS export

* Debugging of MapAlignerPoseClustering in case of NaN values (Eugen)

Afternoon breakout groups:

* TopDown meeting (2pm, TopDown guys)
  * ProForma meeting
  * Study how pytorch could be used in OpenMS - Kyowon Timo

* Metabolomics high-throughput workflow (continued, Axel, Efi): 
  * investigate properties of false positive features
  * metadata table generation for GNPS export

* ID datastructure (Eugen)

 
## Day 5: Friday
9 am Recap
10 am morning breakout groups
2 pm identification of open action points and responsibilities, planning of next user meeting, regular events and hackathons
3 pm afternoon breakout groups 
6 pm linter deadline

Recap:
Top Down group
- FLASHDeconv test
- Wizard refactoring
- PR polishing
- Pro Forma 2.0 talk and discussion
- MASHsuite integration, protocols for different instruments etc. example for parameter registration https://github.com/OpenMS/OpenMS/blob/develop/src/topp/PeakPickerHiRes.cpp#L183-L184

Metabolomics:
- Requantification false positives can be removed with quality filter in feature finder metabo (removes 80% to 90%)
- Will be added to the tool
- Workflow polishing
- Improved ID mapping via feature ID instead of retention time / m/z

ID datastructure:
- ID data structure sqlite format performance bottleneck investigation
- Testing of the new ID data structure and sqlite format

Misc:
- Debugging the nightly test failures
- 3.0 Release and paper discussion. Started paper draft data dump

Morning breakout groups/sessions:
* Top Down meeting with Oliver
  * Discuss possible GUI for FLASHSuite - Timo Kyowon Jihyung

Action points and responsibilities:
- VIP+ grant, letter of support, KNIME, tech transfer
- Date for developer meeting 2023 (Tjeerd: propose dates 17-22 April 2023, 13-18 March)
- Date for user meeting 2022 (Timo: Find out if we will do this partner's ELIXIR, propose date September?)
- Training events (Sam: talk to Mohammad to take over outreach to conferences and give update on responses)
- Release 3.0 planning (Julianus)
- OpenMS 3.0 paper (Sam: Biweekly catch up, write-a-thon)
- Retreat related: photos (all), recordings (Julianus), collection of expenses (Hendrik sheet, second page)
- https://de.surveymonkey.com/r/denbi-course?sc=cibi&id=000340
- contact hotel (Jihyung: contact with names, university billing address, emails, Timo: receipt paid via booking.com)
- ID data structure: documentation, testing (equality on structure and file level), TOPPView integration, Create sqlite queries that replace the address based primary and secondary keys by the actual value(s), export in e.g., TextExporter
- Top Down: set up regular meetings with Oliver (Kyowon: bi-weekly)
- Metabolomics: regular meetings with Axel and Efi for finishing the workflow (Efi)
- MapAlignment issue
- MetaboliteAdductDecharger issue with adducts (losses vs. adducts), negative ion mode issues?
- See how MapAlignmentTreeBased could be changed to also work with non-ID data, MapAlignerSpectrum?
- pyTorch integration? onnx integration?
- Job description for Qt developer or PhD student (Kyowon)