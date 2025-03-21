Schedule and todo's for 2025 meeting.

### Pre-meeting on Sunday 16 March
- grant writing for OpenMS and grant money (CZI)

### Main meeting from Monday 17 March until Friday 21 March
Welcome and Introductions:
- Lightning talks: introduce yourself and your research

Round-table discussions:
- How can OpenMS stay relevant in academia and for commercial use
- Future of metabolomics in OpenMS?
- Current state of default analysis workflows in OpenMS and support of novel instruments. (TMT, LFQ, DDA, DIA)

- Infrastructure
  - Discuss: refactor pyOpenMS to a separate repo? pro or even more issues with keeping the documentation versioned?
  - move to another hoster for Docs/Release (away from EKU)

- still no wide support for FAIMS and IM in OpenMS (see e.g. https://github.com/OpenMS/OpenMS/pull/7851, ...)
- WebApps discussion: how to host apps that require larger memory resources; scheduling of tasks
- MSSimulator 2.0

Tutorials:
- pyOpenMS tutorial
- Streamlit tutorial

Possible hackathon:
- ditch GLPK&CoinOR, switch to https://highs.dev/ (can someone add context here. is everything we need covered by highs.dev? what is the packaging situation etc.)
- Review issues in OpenMS/website/pyopenms + docs
- Discuss and remove tools in next release
- Publication 
- move to another hoster for Docs/Release (away from EKU)
- finish TMT PR by Julianus
- making pyopenms more pythonic (look into pyx files for e.g. overloads)

### Post-meeting on Saturday 22 March
- meeting of focus groups

# Minutes

## Monday
- Timo gives introduction and welcome.
  - Past, present and future of OpenMS
  - How to get people to cite and recognize OpenMS
    - Print "please cite" message at installation
  - 15 articles published last year
  - How to handle github issues
    - Peter and Tjeerd to work on best practices. (Always assign to Chris)
  - GSoC - accepted as umbrella org.
    - ~450 students joined the Discord channel
  - 2025 Roadmap
    - merge in top-down tools
    - large-scale match between runs
    - Ion Mobility support
  - Ion mobility work
    - Separating isobaric proteoforms by ion mobility
    - Library free workflow
    - Feature specific boundary peak-picking
    - MHCquant2 (featuring +IMDeep)
    - Peak Picking TimsTOF
- Afternoon discussion on strategy
  - We need to increase usage numbers in Germany
  - Get multiple year statistics

## Tuesday
- Yasset gives keynote about quantMS
  - Public data reanalysis
  - Based on standard file formats
    - QuantMS.io
  - Curated AI ready dataset
  - FAIR
  - ms2rescore
  - QuantMS is the only workflow that continues to use multiple search engines
  - Add top-down support?


Hackathon:
- Release 3.4 (Peter, Tom, Sam)
- Top-Down (Tom, Kyowon, Timo)
- FAIMS (Chris, Timo) https://github.com/OpenMS/OpenMS/pull/7919/files
- Issue cleanup - website, docs, webapps (Matteo, Tjeerd, Arslan)
- QC (Yasset, Chris)

-Tom contacts people at research institutions across Germany/EU regarding workshops

## Wednesday
- File format discussion
- discuss zarr/parquet/hdf5 as a storage solution for mass spectra
- Focus groups

## Friday
- Summary and wrap
  - Matteo updated the apps on the website and organized them into categories.
    - Discussion about the best way to organize tools
    - Putting tools/apps in categories a tree-like structure
    - Everyone with publications write to Chris
  - Isobaric reagent detection
    - Prototyped tool to tell if a mzml file is labelled
  - PyOpenMS fixes
    - Fixed wrapping issues on everything besides ARM64
  - Spring cleaning
    - removed old mascot adapter
    - drafting FAIMS support for featurefindermultiplex
  - Top-down
    - Need to merge in new version of FLASHTools
    - do we wait on 3.4.0?
      - start process hope that we can put new FLASHTools in?
  - Update of THIRDPARTY
    - Check if pyopenms uses correct versions
    - fix pepxml (probably?) issue.
- Yasset talk on quantms.io


Hackathon:
- Isobaric reagent detection (Chris)
- pyOpenMS fixes (Timo)
- Application page website (Matteo)
- Spring cleaning (removed old MascotAdapter, Timo)
- Update of contrib, thirdparty tools (Sam)
- Top-Down (Tom, Kyowon)

## Friday
- support of quantms.io, a parquet-based result format that could be turned into a replacement of many of our file formats
- mzPeak performance
- fast isobaric analyzer PR?
