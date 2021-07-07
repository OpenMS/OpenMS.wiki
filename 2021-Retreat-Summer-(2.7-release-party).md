Date: Friday 16 July 2021

Place: Online with space (and snacks) at Sand

Github project: https://github.com/OpenMS/OpenMS/projects/46

Release preparation instructions from: https://github.com/OpenMS/OpenMS/wiki/Preparation-of-a-new-OpenMS-release#release_manager

Release checklist: https://github.com/OpenMS/OpenMS/issues/5402

<a name="release_developer"></a>
### What has each developer to do for a release?

OpenMS developers are responsible for the tasks assigned by the release manager. 

Additionally, he should determine tasks that might be not obvious to the release manager.

For instance:

1. Communicate if his classes not ready for release
1. Look at the closed github Pull requests filtered by finished, merged PRs since the last release, for example: is:pr is:closed merged:>=2019-02-25 in order to determine general changes of interest to communicate
1. Update the CHANGELOG file with information not contained in pull request messages (also document all parameter names of TOPP tools which have changed!
the easiest way to do this: take all INI files from previous release and call: "<tool> -write_ini bla.ini -ini <previous.ini>" and look at output)
1. Check his/her classes and TOPP tools. Keep in mind that missing documentation scares off potential users!

* Documentation:

**OpenMS**

1. Write / correct tutorials
1. Write / correct class documentation
1. Complete method documentation

**TOPP**

1. Write / correct tutorial
1. Check if each TOPP/UTIL is listed on the TOPP/UTIL documentation page and has the correct category in the source-code (TOPPBase)
1. Write / correct doxygen documentation of each tool
1. Proof-read the output of <TOPP-tool> –help
1. Check if all parameters and sections are documented in INI files (-write_ini and INIFileEditor).