# Short description of our Jenkins CI/CD server and jobs:

**URL:** https://abibuilder.informatik.uni-tuebingen.de/jenkins/view/OpenMS/

## Important jobs: 
- [openms_contrib_pr](https://abibuilder.informatik.uni-tuebingen.de/jenkins/view/OpenMS/job/openms_contrib_push/)  
When a PR is updated or created, it builds contrib on a large set of platforms.
Although other jobs (e.g. the OpenMS ones) usually build their own contrib based on the commit in the their Git submodule, make sure that it passes on all platforms before merging (https://abibuilder.informatik.uni-tuebingen.de/archive/openms/contrib/)

- [openms_contrib_push](https://abibuilder.informatik.uni-tuebingen.de/jenkins/view/OpenMS/job/openms_contrib_push/)  
When a push is made to contrib (e.g. after a merged PR), it builds contrib on a large set of platforms and uploads it into the build archive for potential use of other jobs on the same platform or for users. This is mainly unused right now because we switched to complete rebuilds in the OpenMS jobs.

- [openms_nightly](https://abibuilder.informatik.uni-tuebingen.de/jenkins/view/OpenMS/job/openms_nightly/)  
Triggered by pushes to the nightly branch of OpenMS (another job openms_nightly_mergeFromDevelop, merges develop every night or on request). Builds a series of different builds and in the end (if at least the packaging goes through with the all tests) does deployment and sets a status to the nightly branch and all PRs. Subjobs are packaging (for KNIME, doc and Installers), coverage, and supplement (currently only a Linux ASan build). Deployment phase uploads the different artefacts to subfolders in the build archive (https://abibuilder.informatik.uni-tuebingen.de/archive/openms/). The KNIME subjobs build an update site under (https://abibuilder.informatik.uni-tuebingen.de/archive/openms/knime-plugin/updateSite/nightly/). Update site can be used directly in KNIME. It can be restarted manually on [this page](https://abibuilder.informatik.uni-tuebingen.de/jenkins/view/OpenMS/job/openms_nightly/github-branch/). Usually you should select the "nightly" branch to not mix the job and test results in the "last builds" overview.

- [openms_pr_ci](https://abibuilder.informatik.uni-tuebingen.de/jenkins/view/OpenMS/job/openms_pr_ci/)  
Builds automatically every PR. Cancels a job if a new commit for the same PR is pushed. Can be started manually on [this page](https://abibuilder.informatik.uni-tuebingen.de/jenkins/view/OpenMS/job/openms_pr_ci/github-pullrequest/) by clicking "Build" at your PR number. Listens to comments on the PR page on GitHub and rebuilds with the comment "rebuild jenkins".

- [openms_user_experimental/openms_test](https://abibuilder.informatik.uni-tuebingen.de/jenkins/job/openms_user_experimental/openms_test)  
This is a replicate of the nightly job pipeline, to be triggered manually on a user specified branch. Has to be triggered via "Build with parameters" (the Play symbol). Do not start the subjobs only if you don't know what you are doing.


## General:
- Most jobs also upload their test results to [CDash](http://cdash.openms.de/index.php?project=OpenMS) with prefix "nightly" or "pr-XYZ" and suffixes of the build steps (also categorized if possible). There is no direct link yet, please look for the date and the pr number.
- Look at **logs in Jenkins**:
    Go to (sub)job overview in Jenkins, click on the build number you are interested in (default page shows latest), click on the platform/compiler combo in the matrix.
    Then click on either:
    * "Testergebnisse" (in the bottom-middle) to see a digest of failed tests like in CDash
    * "Konsolenausgabe" (on the left) to see the console output of the shell script (the parts not redirected into log files).
    * "Buildartefakte" (in the top-middle) to see detailed logs directly saved from the build machine. Artefacts contain usually the following:
        - build folder: A subset of the actual build folder. Like what you do with your local CMake. It copies the test outputs of different steps so they don't get overwritten. Therefore navigate into the $BuildStep_Testing/Testing folder and look e.g. in Temporary for the full log output. Build step General describes Tool and Class tests.
        - log folder: These are detailed logs by the system (e.g. for setting up the build environment, apt-get, wget logs etc.; and advanced console log)
    * "Arbeitsbereich" (on the left) If the job was not built on Docker/Linux you will be able to directly look into the full Workspace of the latest job. You will have all the files there as used for the latest build.

Happy coding!
