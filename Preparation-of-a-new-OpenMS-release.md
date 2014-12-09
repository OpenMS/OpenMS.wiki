[What has the release manager to do for a release?](#release_manager)

[What has each developer to do for a release?](#release_developer)

[How is a major release done?](#release_major)

[How are the binary release packages for different Linux distributions created?](#release_package)

[How are the binary release packages for Mac OS X created?](#release_mac_package)

<a name="release_manager"></a>
### What has the release manager to do for a release?

The release manager is responsible for the organization of an OpenMS release.

1. In general: distribute tasks among developers
1. Preparing the release candidate
    1. Check and fix automatic tests on all platforms
    1. Check for and fix release critical/blocker issues on github
    1. Check and fix compile warnings in CDASH
    1. Check and fix compile warnings/erros for the **latest** gcc/cl version (32 and 64 bit)
    1. Check if all examples in OpenMS/doc/code_examples/ compile.
    1. Check and fix checker violations
    1. Check and fix static code and style analysis 
        1. cpplint violations (can be fixed with uncrustify)
        1. cppcheck (in general manually fixed, check if newer version of tool exists)
        1. spelling (use spell checker script in tools)
        1. Run coverty, communicate result and fix / check at least critical bugs
    1. Update the CHANGELOG file based on pull request information
    1. Update the list of active maintainers in tools/ACTIVE_MAINTAINERS
    1. Create release branch
    1. Add release branch to CDASH
    1. Declare this git revision as release candidate 1

1. Organise packaging/installers
    1. Make sure the binary installer/packages are build for all platforms
    1. Check if all bundled VC distributables match the visual studio version of OpenMS AND third party tools (e.g. MyriMatch)
    1. Check OpenMS installation on target platforms
        1. Check if documentation is available and correct (e.g. version numbers)
        1. Check version and potentially update third party executables (e.g. proteowizard). Be careful not to break anything (happens easily if search engines are updated)
        1. Check if all installed tools can be executed
        1. Check that no third party executables (e.g. search/inference engines) are forgotten or remove them if deprecated
        1. Check if all third party executables (search engines, proteowizard) work
        1. Check if tutorial pipelines run
        1. Check if interactive applications work correctly (e.g. TOPPView, TOPPAS, INIFileEditor, IDEvalutator ...)
        1. Check KNIME installation on target platforms
        1. Check if automatic update in KNIME works

<a name="release_developer"></a>
### What has each developer to do for a release?

OpenMS developers are responsible for the tasks assigned by the release manager. 

Additionally, he should determine tasks that might be not obvious to the release manager.

For instance:

1. Communicate and remove his classes not ready for release from the release branch.
1. Update the CHANGELOG file with information not contained in pull request messages (also document all parameter names of TOPP tools which have changed!
the easiest way to do this: take all INI files from previous release and call: "<tool> -write_ini bla.ini -ini <previous.ini>" and look at output)
1. Check his/her classes and TOPP tools. Keep in mind that missing documentation scares off potential users!
1. Correct errors found by tools/checker.php. The option -u <maintainer> restricts the output to one maintainer. More options are given with –help

* Documentation:

**OpenMS**

1. Write / correct tutorial
1. Write / correct class documentation
1. Complete method documentation

**TOPP**

1. Write / correct tutorial
1. Check if each TOPP/UTIL is listed on the TOPP/UTIL documentation page
1. Write / correct doxygen documentation of each tool
1. Proof-read the output of <TOPP-tool> –help
1. Check if all parameters and sections are documented in INI files (-write_ini and INIFileEditor).

<a name="release_major"></a>
### How is a major release done?

1. Create the binary/source release packages (see below)
1. Upload the Source and Binary packages to SourceForge:
1. Go to the OpenMS' sourceforge site & log in
1. Create a new folder for the release, e.g., OpenMS-1.9 and upload files to this folder
1. Copy the HTML documentation and PDF tutorials of the release to your own FTP server (e.g., 
http://ftp.mi.fu-berlin.de/OpenMS/doc-1.9-official).
1. Update the redirection rule on the website for http://www.openms.de/current_doxygen to point to the current documentation
1. Check the function of the public search engine at http://www-bs2.informatik.uni-tuebingen.de/services/OpenMS-release/search.php
1. Update the website (news, changelog, XML schema files, links for docu and download)
1. Send a mail notification to the announcements mailing list and the general mailing list
1. How is the platform-independent source release package created?

1. Year numbers update in:
<OpenMS>/source/COPYRIGHT
All headers and C files and License.txt (adapt years accordingly) cd <OpenMS> find . -name "*.h" -o -name "*.C" -o -name "*.txt" | xargs sed -i 's/(C) 2003-2011/(C) 2003-2012/g'
Version Number update in:
CMakeLists.txt of contrib.
CMakeLists.txt of OpenMS (three OPENMS_PACKAGE_VERSION_* variables, and the contrib version check)
source/TEST/VersionInfo_test.C
TOPPView and TOPPAS splash screen source/VISUAL/ICONS/.
The GIMP/PhotoShop files can be found in the images SVN module.
Run cmake
Make sure that the tutorial examples in doc/code_examples/ can be compiled and executed (target 'Tutorials_build' and 'Tutorials_exec')
Commit the changes to the SVN repository
Build the documentation that is needed for the release
Check out a fresh working copy of OpenMS
Build the library, and build the documentation using make doc (not doc_internal!).
Build the PDF tutorials using make doc_tutorials.
Make sure that the Parameter documentation was created (see TOPP documentation of a arbitrary TOPP tool).
Make sure the include paths in the documentation are correct.
Run the script tools/make_source_package.sh according to the help shown when executed.
Test installation of contrib and OpenMS from release package
How is the Windows binary release package created?

1. Check out the Windows installer scripts from https://github.com/OpenMS/windows-installer
see win_installer/README for further instructions

### How are the binary release packages for different Linux distributions created?

Prerequisites: make sure the 'rpm' or respective package creation utilities are installed.
Check out the release branch and contrib
Build the contrib libraries
Configure OpenMS using 

```cmake -D CMAKE_INSTALL_PREFIX=/usr -D PACKAGE_TYPE=rpm/deb ..```

 * Build OpenMS: make TOPP UTILS doc doc_tutorials
 * Build the package using make package
 * Rename the package to this naming schema: OpenMS-<version>-<package-nr>_<dist>-<dist-version>_<dist-arch>.<rpm/deb>
 * Profiling and memory leaks and strange behaviour

First check that the executable you are calling actually is the correct one (in case you have multiple OpenMS version installed), and also that it uses the correct OpenMS library (check PATH (Win) or LD_LIBRARY_PATH (Linux)). Otherwise you might get the strangest access violations, pointing to arbitrary code.

<a name="release_mac_package"></a>
### How are the binary release packages for Mac OS X created?

 * Get the search engine executables from the sourceforge SVN
```
svn checkout https://svn.code.sf.net/p/open-ms/code/THIRDPARTY/SEARCHENGINES/MacOS/64bit/ SEARCHENGINES
```
 * Build the contrib and configure OpenMS according to the build instructions but add the following extra flags
```
cmake -DCMAKE_OSX_DEPLOYMENT_TARGET=10.7 -DCMAKE_OSX_SYSROOT=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.8.sdk -DSEARCH_ENGINES_DIRECTORY=<path-to-searchengines>  [regular flags]
```
Note that you may have to customize the `CMAKE_OSX_SYSROOT` according to your setup.
 * Compile and test OpenMS 
 * Reconfigure OpenMS with 
```
cmake -DPACKAGE_TYPE=dmg .
```
 * execute `make final_package`
```
 * rename and upload the generated dog