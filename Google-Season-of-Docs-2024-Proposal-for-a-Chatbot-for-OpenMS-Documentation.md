## Background
[OpenMS](https://www.openms.de) is a cross-platform (Linux, Windows, MacOS) software framework based on a core open source C++ library, that aims to implement all data structures and algorithms required for mass spectrometry (MS) data analyses. [Mass spectrometry](https://en.wikipedia.org/wiki/Mass_spectrometry) is a sensitive high-throughput analytical technique capable of quantitative and qualitative measurement of the molecules of life, including nucleic acids, proteins, and metabolites. OpenMS was first released in 2002 and is currently at release 3.0. As a major milestone, the scientific paper detailing the improvements of OpenMS 3.0 over 2.0 came out this year in [Nature Methods](https://www.nature.com/articles/s41592-024-02197-7). OpenMS was cited in ~1,300 scientific publications in 2023 according to [google scholar](https://scholar.google.com/citations?hl=en&user=tQ26gxIAAAAJ&view_op=list_works&sortby=pubdate), and its tools were used ~3,000 times per week by unique users in the last quarter of 2023.

OpenMS uses modern object-oriented, template-based C++, and extensive documentation is available for several thousand C++ functions of the public API. All development is performed in the open, using [GitHub](https://github.com/OpenMS/OpenMS). The documentation of OpenMS consists of five main parts:
* the [web site](https://www.openms.de), which is the main entry point for OpenMS and was rewritten with partial support from a 2022 Season of Docs grant
* the OpenMS [readthedocs documentation](https://openms.readthedocs.io/en/latest/), which targets beginners and was rewritten with partial support from a 2022 Season of Docs grant
* the pyOpenMS [readthedocs documentation](https://pyopenms.readthedocs.io/en/latest/), which targets beginning developers and was extended with support from a 2021 Season of Docs grant
* the OpenSwath [readthedocs documentation](http://openswath.org/en/latest/), which targets users of OpenSwath and has not been updated since 2019
* the C++ [doxygen documentation](https://abibuilder.cs.uni-tuebingen.de/archive/openms/Documentation/release/latest/html/index.html), which targets developers

## Enhancing the OpenMS documentation with a chatbot
While the OpenMS documentation has improved thanks to multiple grants from the Season off Docs program, it has also grown in size and new users often complain of getting lost in the many pages. As a solution, we propose a chat bot that allows users to ask question in natural language like: "I have a data-independent acquisition data set and want to perform quantitate proteomics. What should I start in the manual"

Generative Artificial Intelligence (AI) and large language models (LLMs) have become popular lately. LLMs like [chatGPT](https://chat.openai.com/auth/login) or [Gemini](https://gemini.google.com) allow for access to all general knowledge of the internet in a highly interactive fashion. Recently, the power of LLMs has been harnessed to improve the documentation interface of bioinformatics software, as in the [pride-chatbot](https://github.com/afg1/pride-chatbot). We propose to use the same approach as in the pride-chatbot for a chatbot that allows users to query the OpenMS documentation.

## OpenMS chatbot scope
The OpenMS chatbot project will:
* Review the current OpenMS documentation system and propose an architecture for the chatbot.
* Encode the OpenMS documentation with a sentence transformer.
* Evaluate the current state of LLMs and propose a best one. For the pride-chatbot, the authors found mistral-7B-instruct-v0.2 the best LLM but as the landscape of LLMs is rapidly changing, we will re-evaluate this choice for this project. 
* Implement the chatbot.

Work that is out-of-scope of the OpenMS chatbot project:
* Changes to the OpenMS web site and the OpenMS C++ doxygen documentation.

The core OpenMS developers Sam Wein, Matteo Pilz, Timo Sachsenberg, and Tjeerd Dijkstra will supervise the OpenMS chatbot project.

## Measuring OpenMS chatbot success
OpenMS receives an average of 300 pull requests per year to add or update classes or functions. Most of these pull requests are from the core OpenMS developers and only 20 of them were from new developers in 2023. We believe that the chatbot will increase the number of pull requests from new developers.
We would consider the OpenMS chatbot project successful if:
* The number of questions posed to the chatbot exceeds 1000 in 2025.
* The number of questions (on GitHub and Gitter) about the four specialised sub-fields increases by 25% in 2025.

## Project timeline
We estimate that this work will take seven months to complete.

Dates | Action items 
------------|--------
May | introduction
June-July | encode documentation with a sentence transformer
Aug | evaluate the current state of LLMs
Sep-Oct | implement the chatbot
November | wrap-up


## Project budget

Budget item | Amount | Running Total | Notes/justifications
------------|--------|---------------|---------------------
introduction |2000.00 |2000.00 | One month
encode documentation with a sentence transformer |2000.00 |4000.00 | One month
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