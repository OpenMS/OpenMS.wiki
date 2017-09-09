[What has the release manager to do for a release?](#release_manager)

[What has each developer to do for a release?](#release_developer)

[How are the binary release packages for windows created?](#release_windows_installer)

[How are the binary release packages for different Linux distributions created?](#release_linux_installer)

[How are the binary release packages for Mac OS X created?](#release_mac_installer)

[How are the source packages created?](#release_source_package)

<a name="release_manager"></a>
### What has the release manager to do for a release?

The release manager is responsible for the organization of an OpenMS release. In general: he distributes tasks among developers, uploads and announces the release. For example, "fix automatic tests" means he should contact authors/maintainers and ask them to fix them before doing it himself.  

1. Preparing the release candidate
    1. Checkout and sync master branch with current develop. **(done)**
    1. Check and fix automatic tests on all platforms **(done)**
    1. Check for and fix release critical/blocker issues on GitHub (both contrib and OpenMS repository)
    1. Check and fix compile warnings in CDASH
    1. Ideally, check and fix compile (some) warnings/errors for the **latest** gcc/cl version (32 and 64 bit) **(Oliver A)**
    1. Check if all examples in OpenMS/doc/code_examples/ compile. **(done)**
    1. Check and fix static code and style analysis **(Lukas)**
        1. cpplint violations (can be fixed with uncrustify, check if new version of tool exists - report as issue if so) **(done)**
        1. cppcheck (in general manually fixed, check if newer version of tool exists - report as issue if so)
        1. Check and fix checker.php script violations [2889](https://github.com/OpenMS/OpenMS/issues/2889) (this does not seem to be critical for the release) **(done)**
        1. Check and fix pyOpenMS failed tests **(done)**
        1. spelling (use spell checker script in tools) [2893](https://github.com/OpenMS/OpenMS/pull/2893) **(done)**
        1. Run coverity, communicate result and fix / check, at least, critical bugs (we could discuss integrating [Coverity Scan](https://scan.coverity.com))
    1. Update the CHANGELOG file with the changed tool parameters (use tools/changelog_helper.sh script) **(done)**
    1. Update year numbers in **(done)** [2881](https://github.com/OpenMS/OpenMS/pull/2881):
        1. /cmake/knime/COPYRIGHT
        1. All headers and cpp files and License.txt and LICENSE (see the update_header_dates.sh script in the tools folder) ```
    1. Update Version Number in **(done)** [2881](https://github.com/OpenMS/OpenMS/pull/2881):
        1. CMakeLists.txt of OpenMS (three OPENMS_PACKAGE_VERSION_* variables, and the contrib version check)
          
           ```
              set(OPENMS_PACKAGE_VERSION_MAJOR "2")
              set(OPENMS_PACKAGE_VERSION_MINOR "0")
              set(OPENMS_PACKAGE_VERSION_PATCH "1")
           ```
        1. In /src/tests/class_tests/openms/source/VersionInfo_test.cpp the method test:    
           ```
              START_SECTION((static VersionDetails getVersionStruct()))
           ```
        1. In source/src/tests/topp/WRITE_INI_OUT.ini, src/tests/topp/INIUpdater_1_noupdate.toppas and src/tests/topp/INIUpdater_3_old_out.toppas
        1. TOPPView and TOPPAS splash screen in (src/openms_gui/source/VISUAL/ICONS/). The original GIMP/PhotoShop files can be found in the github OpenMS/images repository.
        1. Cfg_Version in the NSIS windows install script (Cfg_Version.nsh)
        1. Optionally in the ini files of the tests in OpenMS/src/tests/topp/ (gets rid of warnings during tests. Might use a script in the future)
        1. In the source/cmake/MacOSX/fixdmg.sh for the Mac bundle


    1. Update the list of active maintainers in tools/ACTIVE_MAINTAINERS (looks good) **(done)**
    1. Update the list of authors in AUTHORS **(done)** [2881](https://github.com/OpenMS/OpenMS/pull/2881)
    1. Check if novel tools are listed in TOPPToolHandler and in ToolsDialog (if applicable) **(done)**
    1. Update the openms.bib file on our wordpress instance with novel publications by logging in, clicking on OpenMS in the upper left, selecting Media (on the left), searching for ${CURRENTYEAR}.bib, saving and deleting it if present and reuploading an updated version.

1. Organize packaging/installers
    1. Check if all bundled VC redistributables match the visual studio version of OpenMS AND third party tools
    1. Check if prerequisites installer used by KNIME (http://sourceforge.net/projects/open-ms/files/OpenMS/OpenMS-1.10/OpenMS-1.10-win32-prerequisites-installer.exe/download ; YES still svn and 1.10) to fetch missing packages bundles the correct VC redistributables
    1. Check version and potentially update third party executables (e.g. proteowizard). Be careful not to break anything (happens easily if search engines are updated). Do not forget to update the License.txt of OpenMS concerning links and licenses of the Thirdparty tools. **(done)** [23](https://github.com/OpenMS/THIRDPARTY/pull/23)
    1. Make sure the binary installer/packages are built for all platforms, including KNIME
(e.g. MyriMatch) (Lukas)
    1. Declare this git revision as **release candidate 1**
    1. Check OpenMS installation on target platforms and KNIME: https://github.com/OpenMS/OpenMS/wiki/Testing-a-OpenMS-release-candidate **(Lukas)**
1. Fix bugs and declare release candidate N until stabilization
1. Test and update (!) KNIME tutorial workflows as some parameters might have been removed or changed. This usually requires replacing a node (which still has the old parameters) with the corresponding KNIME node from the new release. Please make sure that you adapted all parameters (including advanced ones) to match the ones used with the old node.**(Eugen)**
1. Tagging
    1. Checkout master branch (and once more confirm that it is in sync with current release revision). Create a git tag for the release revision (e.g. `git tag Release2.0.0`) of OpenMS (call `git tag` to see the format of previous tags) and push it to master (`git push upstream Release2.0.0`). (OpenMS installer is build from master). On github, you should see your tag listed under "release" (right to the list of "branches")
    1. Switch to knime genericworkflownodes (https://github.com/genericworkflownodes/de.openms.knime). Checkout and sync master branch with current develop branch. Create a git tag for the release revision (e.g. `git tag Release2.0.0`) and push it back to the de.openms.knime genericworkflownodes (git push upstream Release2.0.0). (All OpenMS stable KNIME packages are build from this master and the OpenMS master). On github, you should see your tag listed under "release" (right to the list of "branches")
    1. Do the same checkout, sync and tagging for contrib, Tutorials, THIRDPARTY, windows-installer repositories.
    1. Make sure that after a successful build of the community contributions on the KNIME Jenkins (e.g. https://community.knime.org/jenkins/job/de.openms.knime.update-trunk/) to label the build as "Keep forever" (upper right of the overview page of a specific build) and tag it with the released version number of OpenMS (so that it is selectable as an alternative in KNIME (when "Show old version" is activated) for older workflows once this release is outdated.


1. Deploy and Announce the release
    1. Create a new GitHub Release and attach the installers and the complete source release (src + doc + contrib)
    1. Upload the files to sourceforge (e.g. sftp to SFUSER@frs.sourceforge.net/home/pfs/project/o/op/open-ms/OpenMS/RELEASE_NAME
    1. Copy the HTML documentation and PDF tutorials of the release to your own FTP server (e.g.,  http://ftp.mi.fu-berlin.de/OpenMS/doc-1.0-official).
    1. Create a release of the OpenMS/Tutorial for the current version
    1. Update the redirection rule on the website for http://www.openms.de/current_doxygen to point to the current documentation (also update the softlink http://ftp.mi.fu-berlin.de/pub/OpenMS/release-documentation/html/index.html on the ftp server at FU-Berlin; used in the KNIME help for nodes)
    1. Update the website (news, changelog, XML schema files, links for docu and download)
    1. Send a mail notification to the announcements mailing list and the general mailing list
    1. Update the OpenMS wikipedia.org site https://en.wikipedia.org/wiki/OpenMS
    1. Create an update versions.txt file used by the REST server (abibuilder0) during update checks (use tools/rest_server_update_helper.sh)

<a name="release_developer"></a>

### What has each developer to do for a release?

OpenMS developers are responsible for the tasks assigned by the release manager. 

Additionally, he should determine tasks that might be not obvious to the release manager.

For instance:

1. Communicate if his classes not ready for release
1. Update the CHANGELOG file with information not contained in pull request messages (also document all parameter names of TOPP tools which have changed!
the easiest way to do this: take all INI files from previous release and call: "<tool> -write_ini bla.ini -ini <previous.ini>" and look at output)
1. Check his/her classes and TOPP tools. Keep in mind that missing documentation scares off potential users!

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

1. How is the platform-independent source release package created?
Run cmake
Make sure that the tutorial examples in doc/code_examples/ can be compiled and executed (target 'Tutorials_build' and 'Tutorials_exec')
Commit the changes to the SVN repository
Build the documentation that is needed for the release
Check out a fresh working copy of OpenMS
Build the library, and build the documentation using make doc (not doc_internal!).
Build the PDF tutorials using make doc_tutorials.
Make sure that the Parameter documentation was created (see TOPP documentation of an arbitrary TOPP tool).
Make sure the include paths in the documentation are correct.
Run the script tools/make_source_package.sh according to the help shown when executed.
Test installation of contrib and OpenMS from release package

### How is the Windows binary release package created? ###

1. Check out Thirdparty binaries from https://github.com/OpenMS/THIRDPARTY and flatten the directories to only have
the versions for your platform/architecture as direct subfolders.
1. Check out the Windows installer scripts from https://github.com/OpenMS/windows-installer
see win_installer/README for further instructions


### How are the binary release packages for different Linux distributions created?

Prerequisites: make sure the 'rpm' or respective package creation utilities are installed.
Check out the release branch/tag and contrib
Build the contrib libraries
Configure OpenMS using 

```cmake -D CMAKE_INSTALL_PREFIX=/usr -D PACKAGE_TYPE=rpm/deb ..```

 * Build OpenMS: make TOPP UTILS doc doc_tutorials
 * Build the package using make package
 * Rename the package to this naming schema: OpenMS-<version>-<package-nr>_<dist>-<dist-version>_<dist-arch>.<rpm/deb>
 * Profiling and memory leaks and strange behaviour

First, check that the executable you are calling actually is the correct one (in case you have multiple OpenMS version installed), and also that it uses the correct OpenMS library (check PATH (Win) or LD_LIBRARY_PATH (Linux)). Otherwise, you might get the strangest access violations, pointing to arbitrary code.

<a name="release_mac_package"></a>
### How are the binary release packages for Mac OS X created?

 * Get all third party executables from git into a flat folder hierarchy (e.g. using svn export functionality):
```
svn export --force https://github.com/OpenMS/THIRDPARTY/branches/master/All $THIRDPARTY_PATH
svn export --force https://github.com/OpenMS/THIRDPARTY/branches/master/MacOS/$ARCH $THIRDPARTY_PATH
```
 * Clone and build the contrib and configure OpenMS according to the build instructions but add the following extra flags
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

 * rename and upload the generated dog

<a name="release_source_package"></a>
### How are the source packages created?

A source package contains:
* The full contrib sources from our Git subrepo https://github.com/OpenMS/contrib.
* The OpenMS source code of the release/master branch.
* And a fully built documentation (`make doc && make doc_tutorials`) with tutorials and class descriptions.

The tarball should be called OpenMS-$VER-sources.tar.gz and contain an OpenMS-$VER folder.
Inside that folder you have the usual structure of the Git repository plus a "contrib" subfolder. Documentation should be copied into the already existent "doc" folder. A script for doing this automatically (on Mac or Linux) is provided in the tools folder (make_source_package.sh). Look inside for the few command line options.