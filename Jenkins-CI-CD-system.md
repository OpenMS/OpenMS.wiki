# Short description of our Jenkins CI/CD server and jobs:

**URL:** https://abibuilder.informatik.uni-tuebingen.de/jenkins/view/OpenMS/

## Important jobs: 
- [openms_contrib_push](https://abibuilder.informatik.uni-tuebingen.de/jenkins/view/OpenMS/job/openms_contrib_push/)  
When a push is made to contrib, builds contrib on a large set of platforms and uploads it into the build archive.
Other jobs depend on a working contrib build of the same platform-compiler combo being uploaded (https://abibuilder.informatik.uni-tuebingen.de/archive/openms/contrib/)

- [openms_nightly](https://abibuilder.informatik.uni-tuebingen.de/jenkins/view/OpenMS/job/openms_nightly/)  
Triggered by pushes to the nightly branch of OpenMS (another job openms_nightly_mergeFromDevelop, merges develop every night or on request). Builds a series of different builds and in the end does deployment and sets a status to the nightly branch and all PRs. Subjobs are packaging (for KNIME, doc and Installers), coverage, and supplement (currently only ASan). Deployment phase uploads the differnt artifact to subfolders in the build archive (https://abibuilder.informatik.uni-tuebingen.de/archive/openms/). KNIME jobs build an update site under (https://abibuilder.informatik.uni-tuebingen.de/archive/openms/knime-plugin/updateSite/nightly/). Update site can be used directly in KNIME.

- [openms_pr_windows_ci](https://abibuilder.informatik.uni-tuebingen.de/jenkins/view/OpenMS/job/openms_pr_windows_ci/)  
Builds all tests on Windows for every PR and sets the status on Github.

## General:
- Most jobs also upload their test results to **CDash** with prefix "nightly" or "pr-XYZ" and suffixes of the build steps (also categorized if possible). There is no direct link yet, please look for the date and the pr number.
- Look at **logs in Jenkins**:
    Go to (sub)job overview in Jenkins, click on the build number you are interested in (default page shows latest), click on the platform/compiler combo in the matrix.
    Then click on either:
    * "Testergebnisse" (in the bottom-middle) to see a digest of failed tests like in CDash
    * "Konsolenausgabe" (on the left) to see the console output of the shell script (the parts not redirected into log files).
    * "Buildartefakte" (in the top-middle) to see detailed logs directly saved from the build machine. Artefacts contain usually the following:
        - build folder: A subset of the actual build folder. Like what you do with your local CMake. It copies the test outputs of differnt steps so they dont get overwritten. Therefore navigate into the $BuildStep_Testing/Testing folder and look e.g. in Temporary for the full log output. Build step General describes Tool and Class tests.
        - log folder: These are detailed logs by the system (e.g. for setting up the build environment, apt-get, wget logs etc.; and advanced console log)
    * "Arbeitsbereich" (on the left) If the job was not built on Docker/Linux you will be able to directly look into the full Workspace of the latest job. You will have all the files there as used for the latest build.

Happy coding!
