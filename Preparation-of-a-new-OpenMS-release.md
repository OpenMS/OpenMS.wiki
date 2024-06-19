[What has the release manager to do for a release?](#release_manager)

[What has each developer to do for a release?](#release_developer)

[How are the binary release packages for windows created?](#release_windows_installer)

[How are the binary release packages for different Linux distributions created?](#release_linux_installer)

[How are the binary release packages for Mac OS X created?](#release_mac_package)

[How are the source packages created?](#release_source_package)

[How are the pyOpenMS packages released?](#pyopenms_release)

[How can the release candidate be tested?](#release_candidate_testing)

<a name="release_manager"></a>
### What has the release manager to do for a release?

The release manager is responsible for the organization of an OpenMS release. In general: they distributes tasks among developers, uploads and announces the release. For example, "fix automatic tests" means they should contact authors/maintainers and ask them to fix them before doing it himself.

1. Preparing the release candidate
    1. Check all the issues labeled with a Release milestone and fix/implement or postpone/relabel them.
    1. Check for and fix release critical/blocker issues on GitHub (in all repositories if possible)
    1. Check and fix automatic tests on all platforms (= nightlies)
    1. Check and fix or at least reduce compile warnings in CDASH
    1. Check if all examples in OpenMS/doc/code_examples/ compile.
        1. Build OpenMS with ENABLE_DOCS=ON and ENABLE_TUTORIALS=ON
        1. Check in your OpenMS-build/bin folder for the compiled example files
        1. Check if you can run the files
        1. (Optional: Check and fix static code and style analysis)
            1. cppcheck (in general manually fixed, check if newer version of tool exists - report as issue if so)
            1. Check and fix checker.php script violations
        1. Check and fix pyOpenMS failed tests
        1. (Optional: Spelling (use spell checker script in tools))
    1. (Optional: Update the CHANGELOG file with the changed tool parameters (use tools/changelog_helper.sh script)
Note: New GUI tools don't generate ini files and therefore must be excluded from the script (e.g, add it to the line with `grep -v -e "Tutorial\|TOPPAS\|TOPPView\|INIFileEditor\|SEARCHENGINES\|OpenMSInfo\|GenericWrapper\|Testing\|SwathWizard"`). TODO AUTOMATE!)
    1. Double-check year numbers (should have been updated by the GitHub Action https://github.com/OpenMS/OpenMS/actions/workflows/update_version_numbers.yml every year) in:
        1. /cmake/knime/COPYRIGHT
        1. All headers and cpp files and License.txt and LICENSE (see the update_header_dates.sh script in the tools folder)
    1. Double-check Version Number (should have been updated on develop after the last release, with the GitHub Action) in:
        1. CMakeLists.txt of OpenMS (three OPENMS_PACKAGE_VERSION_* variables, and the contrib version check)
          
           ```
              set(OPENMS_PACKAGE_VERSION_MAJOR "2")
              set(OPENMS_PACKAGE_VERSION_MINOR "0")
              set(OPENMS_PACKAGE_VERSION_PATCH "1")
           ```
        1. In `src/tests/class_tests/openms/source/VersionInfo_test.cpp`, the method test:    
           ```
              START_SECTION((static VersionDetails getVersionStruct()))
           ```
        1. In `src/tests/topp/WRITE_INI_OUT.ini` and `src/tests/topp/INIUpdater_1_noupdate.toppas`.
        1. Optionally in the ini files of the tests in `src/tests/topp/` (gets rid of warnings during tests. Might use a script in the future)
        1. In `src/pyOpenMS/doc/Manual.tex`
        1. Update the pyopenms version in the pyopenms documentation ([https://github.com/OpenMS/pyopenms-docs/](https://github.com/OpenMS/pyopenms-docs/))
        1. Update the version in the openms documentation ([https://github.com/OpenMS/OpenMS-docs](https://github.com/OpenMS/OpenMS-docs)) TODO:confirm that this gets affected
        1. Update website with version number ([https://github.com/OpenMS/OpenMS-website](https://github.com/OpenMS/OpenMS-website)) TODO:confirm that this gets affected
        1. Update conda version number ([https://github.com/bioconda/bioconda-recipes/blob/master/recipes/openms-meta/meta.yaml](https://github.com/bioconda/bioconda-recipes/blob/master/recipes/openms-meta/meta.yaml)) TODO:confirm that this needs to be done

    1. (Optional: Update the list of active maintainers in tools/ACTIVE_MAINTAINERS )
    1. (Optional: Check if new developers added themself to the list of authors in AUTHORS )
    1. Check if novel tools are listed in TOPPToolHandler and in ToolsDialog (if applicable)
    1. Check if #tutorial_library_overview in doc/doxygen/public/developer_tutorial.doxygen is up-to-date
    1. Check if library version (e.g., "Qt 5.9", minimum cmake version) mentioned in build instructions match to requirements in cmake files (in the doxygen files e.g., https://github.com/OpenMS/OpenMS/blob/develop/doc/doxygen/install/install-linux.doxygen).
    1. (Optional: Run the Python extension checker to ensure that the public API is accessible through the pyOpenMS Python wrapper.)
        1. Run the doc target `make doc_xml`
        1. Identify missing wrappers:

            1. Run the checker (this assumes running it in the source folder, not the build folder): 

            ```
            $ mkdir pxd_out_folder
            $ python tools/PythonExtensionChecker.py --bin_path ../../builds/openms/ --src_path . \
              --ignore-file tools/pychecker_ignore.yaml --pxds-out pxd_out_folder
            [...]
            Parsed public methods 4752 (of which were missing 910 and 730 were operator/destructors)
              - wrapped 3842
              - unwrapped operators/destructors 730
              - unwrapped methods 180
            [...]
            - Could not find associated pxd file : 27
            - Could not find matching class in pxd file : 7
            ```
   
            1. The above output indicates that there are 180 methods that are currently not wrapped and 34 classes that are not wrapped at the moment (for these classes, you can use the `pxd` files in `pxd_out_folder` as starting point for wrapping). Note that it will complain about missing classes/methods that are not wrapped unless they are explicitly marked as not part of the public API in `tools/pychecker_ignore.yaml`
        1. Add missing classes either to the `tools/pychecker_ignore.yaml` file or add the corresponding `pxd` file from `pxd_out_folder` to `src/pyOpenMS/pxds/` (potentially some manual assembly required)
    1. Check version and potentially update third party executables (https://github.com/OpenMS/THIRDPARTY) (e.g. proteowizard, search engines like comet). Be careful not to break anything (happens easily if search engines are updated. You will most likely see failing tests or changed output files). Do not forget to update the License.txt of OpenMS concerning links and licenses of the Thirdparty tools. Also note that you might need to update the search engine version in other places like the conda recipe for thirdparty tools.
    1. Create the release branch (e.g.: release/2.3.0) from current develop. This will trigger build jobs for the release candidate on github actions for every push. Fix e.g. remaining installer/packaging issues on that branch (see next step for what a successful installer needs to fulfill).
    1. Increment the version number on develop to signal the start of the new development cycle by triggering the GitHub Action manually.

1. Organize packaging/installers (check release candidates [here](https://abibuilder.cs.uni-tuebingen.de/archive/openms/OpenMSInstaller/release/) ). Do everything on a fresh VM. See [https://github.com/OpenMS/OpenMS/wiki/Testing-an-OpenMS-release-candidate](https://github.com/OpenMS/OpenMS/wiki/Testing-an-OpenMS-release-candidate)
    1. Check successful installation (check various custom install on Windows)
    1. Check execution of tools. GUI, some command line tools, all thirdparties
    1. Check KNIME workflows in OpenMS/Tutorials manually or with GitHub Action
    1. Check **nightly** pypi wheels and conda packages on all platforms (conda = linux only). There are no release candidates for this, yet.
1. Test and update (!) KNIME tutorial workflows in the Tutorials repository as some parameters might have been removed or changed. This usually requires replacing a node (which still has the old parameters) with the corresponding KNIME node from the new release (drag&drop on top of it). Please make sure that you adapted all parameters (including advanced ones) to match the ones used with the old node. Please adapt the Tutorial handout, too, if necessary (usually at least the version numbers).
    1. You can try the Workflow comparison tool for that (right-click on the workflows)
1. Tag, deploy and announce
    1. Run the [openms-ci-full](https://github.com/OpenMS/OpenMS/actions/workflows/openms_ci_matrix_full.yml) action manually using the run workflow button. Select "Build and upload packages/installer/documentation? ", " Build and upload KNIME plugins and update site?, "Make tags and create a github release? ", "Update latest to point to this release ", and "Update website and create announcement material for release".
    1. Make sure it finished successfully and created tags on:
        1. [OpenMS/contrib](https://github.com/OpenMS/contrib/tags)
        1. [OpenMS/pyopenms-docs](https://github.com/OpenMS/pyopenms-docs/tags)
        1. [OpenMS/THIRDPARTY](https://github.com/OpenMS/THIRDPARTY/tags)
        1. [OpenMS/Tutorials](https://github.com/OpenMS/Tutorials/tags)
        1. [OpenMS/OpenMS-docs](https://github.com/OpenMS/OpenMS-docs/tags)
        1. [OpenMS/de.openms.knime](https://github.com/OpenMS/de.openms.knime/tags)
    1. Check the softlinks on the buildarchive for the [installer](https://abibuilder.cs.uni-tuebingen.de/archive/openms/OpenMSInstaller/release/latest/) and the [knime-plugin](https://abibuilder.cs.uni-tuebingen.de/archive/openms/knime-plugin/updateSite/release/latest/).
    1. Trigger the GitHub action for a pyopenms pypi build. FIXME
    1. Check the bioconda PR that was created. After successful build: Comment "@Bioconda-Bot please fetch artifacts" (or equivalent) and test the artifacts with (replace versions):

       ```bash
       for py in 3.6 3.7 3.8 do
         conda create -n openmscondatest-$py python=$py
         conda install -c https://${FULLINK_SEE_PR}-gh.circle-artifacts.com/0/tmp/artifacts/packages -c bioconda -c conda-forge openms-thirdparty=$VERSION pyopenms=$VERSION
         conda activate openmscondatest-$py
         OpenMSInfo
         python -c "import pyopenms"
         conda deactivate
       done
       ```

    1. If tests are successful comment "@Bioconda-Bot please add label" and wait for a review of the bioconda maintainer. Then merge.
    1. After the release sync OpenMS/bioconda-recipes/master with bioconda/bioconda-recipes/master via GitHub website. Force push OpenMS/bioconda-recipes/nightly to point to OpenMS/bioconda-recipes/master and update the version numbers in the nightly (increase minor version and add "dev" string) 
    1. Merge changes on the release/master branch back to develop
    1. Make sure that after a successful build of the community contributions on the KNIME Jenkins (e.g. https://community.knime.org/jenkins/job/de.openms.knime.update-trunk/ and latest release) to label the last build of the old version as "Keep forever" (upper right of the overview page of a specific build) and tag it with the released version number of OpenMS (so that it is selectable as an alternative in KNIME (when "Show old version" is activated) for older workflows once this release is outdated. KNIME should automatically fetch the new plugin, once it is softlinked to release/latest on our archive.
    1. Post news to Website and Social Media (check that there are no links to old docu or downloads, otherwise make it point to "latest"). TODO: Add all this to the Jenkins release job
        1. Announce on "OpenMS Team" twitter account
        1. Approve the draft of the "News" item of the OpenMS webpage if auto-generation worked or create one manually.
    1. Check if still current (and update) "Supported Platforms" on main OpenMS webpage
    1. Send a mail notification to the announcements mailing list and the general mailing list
    1. Update the OpenMS wikipedia.org site https://en.wikipedia.org/wiki/OpenMS
    1. Create an update openms_versions.txt file used by the REST server (buildusr@abi-services) during update checks (use tools/rest_server_update_helper.sh)
and update the file in abiservice:/var/www/openms-update/check/resources 
Note: New GUI tools don't support update checks and therefor must be excluded form the script (e.g, add it to the line with ```grep -v -e "Tutorial\|TOPPAS\|TOPPView\|INIFileEditor\|SEARCHENGINES\|OpenMSInfo\|GenericWrapper\|Testing\|SwathWizard" ```)
1. Check links in OpenMS Developer tutorial (how to build OpenMS) and update them if needed
        `doc/OpenMS_tutorial/OpenMS_Tutorial.doxygen`

<a name="release_developer"></a>
### What has each developer to do for a release?

OpenMS developers are responsible for the tasks assigned by the release manager. 

Additionally, they should determine tasks that might be not obvious to the release manager.

For instance:

1. Communicate if their classes not ready for release
1. Look at the closed github Pull requests filtered by finished, merged PRs since the last release, for example: is:pr is:closed merged:>=2019-02-25 in order to determine general changes of interest to communicate
1. Update the CHANGELOG file with information not contained in pull request messages (also document all parameter names of TOPP tools which have changed!
the easiest way to do this: take all INI files from previous release and call: "<tool> -write_ini bla.ini -ini <previous.ini>" and look at output)
1. Check their classes and TOPP tools. Keep in mind that missing documentation scares off potential users!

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

<a name="release_windows_installer"></a>
### How is the Windows binary release package created? ###

1. Check out release branch or tag
1. Build contrib
1. Check out Thirdparty binaries with `git submodule update --init THIRDPARTY` and flatten the directories to only have
the versions for your platform/architecture as direct subfolders.
1. Change to build directory
1. Run `cmake -DSEARCH_ENGINES_DIRECTORY="/your/flattened/THIRDPARTY" -DPACKAGE_TYPE="nsis" $OTHERFLAGS $SOURCE`
1. Run `make TOPP UTILS doc doc_tutorials`
1. Run `make package`

<a name="release_linux_installer"></a>
### How are the binary release packages for different Linux distributions created?

Currently only deb packages are supported!
Prerequisites: make sure the respective package creation utilities are installed (dpkg and dpkg-sh-libdeps)

1. Check out release branch or tag
1. Build contrib
1. Check out Thirdparty binaries with `git submodule update --init THIRDPARTY` and flatten the directories to only have
the versions for your platform/architecture as direct subfolders.
1. Change to build directory
1. Run `cmake -DCMAKE_INSTALL_PREFIX="/usr" -DSEARCH_ENGINES_DIRECTORY="/your/flattened/THIRDPARTY" -DPACKAGE_TYPE="deb" $OTHERFLAGS $SOURCE` (If you do not have access to /usr, you can try to change the directory)
1. Run `make TOPP UTILS doc doc_tutorials`
1. Run `make package`
1. Rename the package to this naming schema: OpenMS-<version>-<package-nr>_<dist>-<dist-version>_<dist-arch>.<deb> or better: Try to use compilers, standard libraries and glibc versions as old as possible to make the package more portable.

First, check that the executable you are calling actually is the correct one (in case you have multiple OpenMS version installed), and also that it uses the correct OpenMS library (check PATH (Win) or LD_LIBRARY_PATH (Linux)). Otherwise, you might get the strangest access violations, pointing to arbitrary code.

<a name="release_mac_package"></a>
### How are the binary release packages for Mac OS X created?

1. Check out release branch or tag
1. Build contrib
1. Check out Thirdparty binaries with `git submodule update --init THIRDPARTY` and flatten the directories to only have
the versions for your platform/architecture as direct subfolders.
1. Change to build directory
1. Run `cmake -DCMAKE_OSX_DEPLOYMENT_TARGET=${AS_OLD_AS_POSSIBLE} -DCMAKE_OSX_SYSROOT=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/${SDK_VERSION_YOU_WANT_TO_USE} -DSEARCH_ENGINES_DIRECTORY="/your/flattened/THIRDPARTY" -DPACKAGE_TYPE="dmg" $OTHERFLAGS $SOURCE`
1. Run `make TOPP UTILS doc doc_tutorials`
1. Run `make package`

Note that you may have to customise the `CMAKE_OSX_SYSROOT` according to your setup. Please use the standard Apple Clang for distribution.

<a name="release_source_package"></a>
### How are the source packages created?

A source package contains:
* The full contrib sources as an updated and initialised submodule (`git submodule update --init contrib`)
* The OpenMS source code of the release branch or tag.
* And a fully built documentation (`make doc && make doc_tutorials`) with tutorials and class descriptions. Copied from a successful build of the same commit.

The tar-ball should be called OpenMS-$VERSION-sources.tar.gz and contain an OpenMS-$VERSION folder.
Inside that folder you have the usual structure of the Git repository plus a "contrib" subfolder. Documentation should be copied into the already existent "doc" folder. A script for doing this automatically (on Mac or Linux) is provided in the tools folder (make_source_package.sh). Look inside for the few command line options.

<a name="pyopenms_release"></a>
### How are the pyOpenMS packages released?

All packages are released through [PyPI pyopenms](https://pypi.org/project/pyopenms/) which hosts the `.wheel` files.
All packages are created with the public runners with GitHub Actions: https://github.com/OpenMS/OpenMS/actions?query=workflow%3Apyopenms-wheels
It runs nightly and on release/* tags.
In the following are some quick details about specialities in the workflow.

1. Linux: 

   Basically uses the manylinux1 docker container from hroest. Needs little patches in the beginning for our init.py, since auditwheel handles the
   dependencies inside the wheel for us.

2. Windows: 

   It is important to use the correct compiler to create the Windows extensions. See 
   [this table](https://wiki.python.org/moin/WindowsCompilers#Which_Microsoft_Visual_C.2B-.2B-_compiler_to_use_with_a_specific_Python_version_.3F): 

   - Python 3.5, 3.6 : Compiler 14.0 (MSVS 2015)
   - Python 3.3, 3.4 : Compiler 10.0 (MSVS 2010)
   - Python 2.6, 2.7, 3.0, 3.1, 3.2 : Compiler 9.0 (MSVS 2008)	
   
   For the internal numbering, see [this article](https://en.wikipedia.org/wiki/Microsoft_Visual_C%2B%2B#Internal_version_numbering).
   Basically **use the right compiler**, configure with Python and follow the install instructions, making the `pyopenms` target will generated the 
   wheels. See also [here](https://github.com/OpenMS/OpenMS/wiki/Build-pyOpenMS-on-Windows) for further information.

3. macOS: 

   Our dependency copying mechanism relies on absolute install_names for all dependencies. We need to fix them e.g. for Qt.
   Also, our include statements expect the headers of each Qt module to be softlinked to the parent folder (as it is done with brew automatically).
   Since we do not use brew, we do it ourselves.

<a name="release_candidate_testing"></a>
### How can the release candidate be tested?
Here you can find a few hints, how the release candidate can be tested for the different systems (OS, KNIME, pyopenms, conda). 
https://github.com/OpenMS/OpenMS/wiki/Testing-an-OpenMS-release-candidate