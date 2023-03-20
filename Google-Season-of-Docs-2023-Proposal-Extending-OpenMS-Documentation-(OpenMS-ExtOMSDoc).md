## Background
[OpenMS](https://www.openms.de) is a cross-platform (Linux, Windows, MacOS) software framework based on a core open source C++ library, that aims to implement all data structures and algorithms required for mass spectrometry (MS) data analyses. It was first released in 2002, is currently at release 2.8 and is licensed under the three clause BSD license. Its contributors are computational mass spectrometrists, bioinformaticians, and data scientists. Among its users are large data repositories like MassIVE (containing ~13,000 public MS datasets) and PRIDE (~20,000 datasets), individuals that value the flexibility and open-source nature of OpenMS and companies in need of customized solutions. OpenMS was cited in ~1,300 scientific publications in 2022 according to [google scholar](https://scholar.google.com/citations?hl=en&user=tQ26gxIAAAAJ&view_op=list_works&sortby=pubdate), and its tools were used ~3,000 times per week by unique users in the last quarter of 2022. The OpenMS team has seen strong interest in its workshops, and over the last years, we have trained between 80 to 120 participants annually (2020 and 2021 numbers are lower due to COVID-19 travel restrictions). Several downstream tools including MSstats, aLFQ, QCloud2 and Skyline have integrated their tools with OpenMS.

[Mass spectrometry](https://en.wikipedia.org/wiki/Mass_spectrometry) is a sensitive high-throughput analytical technique capable of quantitative and qualitative measurement of the molecules of life, including nucleic acids, proteins, and metabolites. For example, direct protein interactions between SARS-CoV-2 and human proteins are essential for virulence (such as the viral spike protein and human ACE2); mass spectrometry has produced a full map of 332 pairwise protein interactions. OpenMS is also used for more specialized purposes like top-down and data independent acquisition (DIA) proteomics, the analysis of cross-linked molecules (both protein-protein and protein-nucleic acid) and nucleic acid identification and quantification.

OpenMS uses modern object-oriented, template-based C++, and extensive documentation is available for several thousand C++ functions of the public API. All development is performed in the open, using [GitHub](https://github.com/OpenMS/OpenMS). The documentation of OpenMS consists of five main parts:
* the [web site](https://www.openms.de), which is the main entry point for OpenMS and was rewritten with partial support from a 2022 Season of Docs grant
* the OpenMS [readthedocs documentation](https://openms.readthedocs.io/en/latest/), which targets beginners and was rewritten with partial support from a 2022 Season of Docs grant
* the pyOpenMS [readthedocs documentation](https://pyopenms.readthedocs.io/en/latest/), which targets beginning developers and was extended with support from a 2021 Season of Docs grant
* the OpenSwath [readthedocs documentation](http://openswath.org/en/latest/), which targets users of OpenSwath and has not been updated since 2019
* the C++ [doxygen documentation](https://abibuilder.cs.uni-tuebingen.de/archive/openms/Documentation/release/latest/html/index.html), which targets developers

## Extending the OpenMS documentation for specialized purposes
With help from earlier Season of Docs grants, the OpenMS manual for beginners and the web site are state-of-the-art. Beginners are directed to ready-to-use workflows in KNIME or in one of the other supported workflow managers (Galaxy and NextFlow). These workflows cover the most common tasks in mass spectrometry-based proteomics and metabolomics.

More advanced users and those with needs that cannot be met with a workflow manager are encouraged to use pyOpenMS, a Python interface to all C++ functions of OpenMS. The examples in the pyOpenMS manual cover the most common use cases, proteomics and metabolomics. However, the more specialized functionality of OpenMS, in particular top-down proteomics, the analysis of cross-linked molecules and nucleic acid identification and quantification, is completely absent from the pyOpenMS manual. DIA proteomics is covered in the OpenSwath manual, but given the fast-paced developments, the existing documentation has become out of date. Since these emerging fields need more expertise in data analysis, users in these fields often find OpenMS appealing. This is because many of the tools available in their respective sub-fields are point-and-click, and cannot be customized to meet their specific needs. Thus, there is a need of extending the documentation with examples from these fields. Moreover, these sub-fields are growing rapidly in importance, and many important details differ from general proteomics. Thus, we also aim to provide introductions to data analysis in each of these sub-fields.

## OpenMS ExtOMSDoc scope
The OpenMS project (code-named OpenMS ExtOMSDoc) will:
* Review the current pyOpenMS and OpenSwath manuals and update to the latest release of OpenMS, currently 2.8 with 3.0 expected in the spring of 2023. 
* Polish the current pyOpenMS tutorial to follow good python programming practices.
* Change the readthedocs manual themes to the PyData theme so that the theme itself is also under version control.
* Add an introduction and code examples of the analysis of [top-down proteomics](https://en.wikipedia.org/wiki/Top-down_proteomics) data.
* Add an introduction and code examples of the analysis of [data independent acquisition proteomics](https://en.wikipedia.org/wiki/Data-independent_acquisition) data.
* Add an introduction and code examples of the analysis of [protein-protein crosslinking](https://www.nature.com/articles/s41467-021-23666-z) data.
* Add an introduction and code examples of the analysis of [RNA mass spectrometry](https://www.nature.com/articles/s41467-020-14665-7) data.
The top-down proteomics, protein-protein crosslinking and RNA mass spectrometry documentation will be added to the pyOpenMS manual, the data independent acquisition proteomics to the OpenSwath manual.

Work that is out-of-scope of the OpenMS ExtOMSDoc project:
* Changes to the OpenMS web site and the OpenMS doxygen documentation.

The core OpenMS developers Kyowon Jeong, Joshua Charkow, Eugen Netz, Sam Wein, Matteo Pilz, Axel Walter, Timo Sachsenberg, and Tjeerd Dijkstra have committed to supervise the OpenMS ExtOMSDoc project.

## Measuring OpenMS ExtOMSDoc success
OpenMS receives an average of 300 pull requests per year to add or update classes or functions. Most of these pull requests are from the core OpenMS developers and only 20 of them were from new developers in 2022. We believe that improved tutorials and exemplary pyOpenMS code will result in more pull requests from new developers for OpenMS.
We would consider the OpenMS ExtOMSDoc project successful if, after publication of the new documentation:
* The yearly number of pull requests by new developers increases by 50% in 2024.
* The number of questions (on GitHub and Gitter) about the four specialised sub-fields increases by 25% in 2024.

## Project timeline
We estimate that this work will take seven months to complete.

Dates | Action items 
------------|--------
May | introduction
June | polish pyOpenMS tutorial and re-theme readthedocs tutorials
July-October | specialty topics introduction and code examples
November | wrap-up


## Project budget

Budget item | Amount | Running Total | Notes/justifications
------------|--------|---------------|---------------------
Review, polish and re-theme pyOpenMS manual |2000.00 |2000.00 | One month
top-down proteomics introduction and code examples |2000.00 |4000.00 | One month
data independent acquisition proteomics introduction and code examples |2000.00 |6000.00 | One month
protein-protein crosslinking introduction and code examples |2000.00 |8000.00 | One month
RNA mass spectrometry |2000.00 |10000.00 | One month
Project t-shirts (10 t-shirts) | 200.00 | 10200.00 | Reuse the OpenMS t-shirt design from ASMS 2019 conference
TOTAL | | 10300.00 |

## Previous experience with GSoD or GSoC
In 2021 we were successful in the GSoD program ([proposal](https://github.com/OpenMS/OpenMS/wiki/Google-Season-of-Docs-2021-Proposal-Restructuring-OpenMS-Developer-Documentation-(OpenMS-ReDevDoc))) and Rahul Agrawal improved documentation on the Python side. In detail he documented over 300 classes distributed over 22 pull requests, made the readthedocs code snippets live by integration with binder and wrote a tutorial showing how to integrate pyOpenMS with Machine Learning methods.

In 2022 we were also successful in the GSoD program ([proposal](https://github.com/OpenMS/OpenMS/wiki/Google-Season-of-Docs-2022-Proposal-Restructuring-OpenMS-Developer-Documentation-(OpenMS-ReDevDoc))). We supplemented the GSoD funds with funds from the Chan-Zuckerberg Initiative (18k) and from the University of Tübingen (6k). We (1) ported the current OpenMS web site dating from 2015 and written in WordPress to static HTML with a modern theme and (2) added an OpenMS manual for starting mass spectrometry data analysts, in a format similar to the pyOpenMS manual. This new manual included the pdf tutorial that was used for training purposes and links to video lectures from the University of Tübingen to explain mass spectrometry concepts. A team of three technical writers helped: Rahul Agrawal worked mostly on the new web site and Tapasweni Patak and Christina Kumar worked mostly in the new manual.

Furthermore, we have been highly active in mentoring GSoC students and participated in the course of three summers under the umbrella of the Open Bioinformatics Foundation (OBF). All students successfully completed GSoC and two of them continued contributing to OpenMS. In 2017 a student added algorithms for high-resolution isotope generators. In 2018, a student improved estimation of error probabilities and extended the project to a master thesis. In 2020, we mentored two students. The first student automatically generated an OpenMS R-package from our python bindings, and the second student developed a novel tool for protein database suitability estimation. For every student, we follow the same principles: provide a friendly atmosphere on equal footing, have frequent meetings and work closely to achieve our joint goal of improving open source software and lowering the barrier of entry for beginners.

Reference:
GSoC 2017 mentors: Timo Sachsenberg, Julianus Pfeuffer, Artem Tarasov, Oliver Alka
https://summerofcode.withgoogle.com/archive/2017/projects/6722516903002112/

GSoC 2018 mentors: Timo Sachsenberg, Julianus Pfeuffer, Oliver Alka
https://summerofcode.withgoogle.com/archive/2018/projects/5921078421487616/

GSoC 2020 mentors: Hannes Röst, Timo Sachsenberg, Oliver Alka and Chris Bielow, Julianus Pfeuffer
https://summerofcode.withgoogle.com/archive/2020/projects/5403269754519552/
https://summerofcode.withgoogle.com/archive/2020/projects/5225514815455232/

## Contact
Open an issue on [gitter](https://gitter.im/OpenMS/OpenMS?) to contact Tjeerd Dijkstra (@tjeerdijk), Kyowon Jeong (@kyowonjeong) or Timo Sachsenberg (@timosachsenberg)
