This page will serve as a high-level description of the work plan for the OpenMS 2022 Documentation Revision. We can redefine and extend the work plan (project scope) because
* we have obtained funding outside of the GSoD program
* we do not need to stick to the letter of the GSoD plan, if we have defendable reasons

# OpenMS ReDevDoc scope (from the [GSoD grant application](https://github.com/OpenMS/OpenMS/wiki/Google-Season-of-Docs-2022-Proposal-Restructuring-OpenMS-Developer-Documentation-(OpenMS-ReDevDoc)))
The OpenMS project (code-named OpenMS ReDevDoc) will:
* Review the current C++ tutorial and update to the latest release of OpenMS, currently 2.8 with 3.0 in the works. 
* Make the C++ documentation similar to the pyOpenMS by porting it to reStructuredText.
* Improve the maintainability of the C++ documentation by combining Doxygen, Breathe and Sphinx in a CMake script.
* Translate the pyOpenMS metabolomics workflow to a C++ tutorial example including KNIME and TOPPAS.
* Create “cheat sheet” that documents the main classes and methods.
* Make a documentation landing page that summarizes all available documentation, both on the C++ and the Python side.

Work that is out-of-scope of the OpenMS ReDevDoc project:
* Substantial changes to the Python API and pyOpenMS tutorial documentation

# OpenMS documentation extras (Timo and Tjeerd)
1. rework and improve the structure of the existing webpage
2. transition to a lightweight web page or framework that is hosted on GitHub (if possible)
3. improve style and design
* Adding tags to manual and tutorial pages so the frequency of accessing can be tracked by Google analytics

# OpenMS documentation CI discussion (Julianus and Tapasweni)
So, we agreed that having the biggest part of the OpenMS documentation on readthedocs is the best solution. It will need manual synchronization when there are larger endpoint changes but this is probably unavoidable and should not be too frequent. Contributors need to be asked to make two PRs. Or the internal team has to take over the second PR to docs.

We will move to readthedocs:

* Tutorials from doxygen
* Tool documentations (will be very tricky since it is a mix of in-source doxygen and generated html from the binaries. We need to checkout OpenMS and get the latest built tools)
* Use cases, applications, workflows from website
* Workflow tutorials? Tricky since it needs to be nicely printable as a handout. And chapters need to be configurable. And needs to be in sync with the actual workflow files
  - handbook/PDFs
* Building instructions
* GitHub wiki

We will keep in doxygen:

* API docs
* coding conventions, developer faq, cpp guide, (link external code against openms)

Website only has news, people, institutions, publications, and landing page

The wiki should only contain onboarding/release/internal instructions and meeting minutes. Everything else will be converted to the target format of where it should end up

We could try to rewrite the non-API doc parts that stay in doxygen to Markdown but Tapasweni found that there are still a lot of issues with the doxygen support and it might be better to stay with doxygen syntax.
Trying doxygen themes is a nice-to-have but developers will not care too much.
Tapasweni even proposed not to couple documentation to releases.
