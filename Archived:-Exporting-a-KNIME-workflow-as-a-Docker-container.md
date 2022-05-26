## See Also
KNIME also has a guide for this docker export. 
Check out [their guide](https://www.knime.com/denbicibi-contributions) as well and consult this one in case of any 
additional questions or issues.

## Prerequisites
- docker
- A Dockerfile for a [base image of KNIME for your platform](https://files.knime.com/sites/default/files/Dockerfile.txt). KNIME is working on a public Dockerhub image, which would get rid of the need to build it yourself. Docker would just pull it automatically from the web.

Notes: On some systems, docker requires administrator rights to run. In this case KNIME will fail to 
export the workflow (when it tries to access the docker daemon) unless it is run with such rights. 
(e.g. ```sudo knime``` on Linux) 

### Set Up

#### Installing de.nbi CIBI extension in your local KNIME GUI
This extension adds an "Export as Docker container" menu option to KNIME that allows a direct export of KNIME workflows as Docker containers.

1. Open KNIME
2. Navigate to "Help -> Install new Software"
3. In field "Work with" add http://update.knime.org/community-contributions/trunk
4. Search for "de.nbi CIBI extension"
5. A KNIME extension should be found, install it

After the installation is finished, restart KNIME and check that in KNIME under "File" in the menu bar there is now a new option 
"Export as Docker container".

#### Building a Base Image for KNIME
Navigate to the path which has your Dockerfile for KNIME (see prerequisites). 
Ensure that the Dockerfile has exactly this name: "Dockerfile" (no extensions etc!).
In your terminal, navigate to the parent directory of the directory that contains "Dockerfile".
In the command below, replace "xx.xx" with your KNIME version and run it.
Note: The patch part of the KNIME version usually does not need to be included. E.g. currently
you should build a knime/knime:3.5 image for KNIME 3.5.1. 
```
docker build -t knime/knime:xx.xx FOLDERWITHDOCKERFILE
```

After the command finished, you can check if the image was created successfully by running:
```
docker images
```
This should print a list of images, including the one you just created (knime/knime with your KNIME version as tag).

#### Exporting a Workflow in KNIME
1. Open your workflow in KNIME
2. Click on "File->Export as Docker container"
3. In the dropdown menu choose your workflow
4. Enter an image name with optional tag (tag is e.g. :0.1) for your workflow(s), e.g. ```openms_tutorial_workflows:0.1``` (name *must* be lowercase)
5. Click on "Finish"


#### Exposing variables of your workflow for access in headless mode
Right-click workflow in the Workflow Repository View (upper left). Click on Workflow Variables in the dropdown menu.
Add as many as you want.
Hint: If you have many variables, it is advisable to just add one variable that represents the path to a configuration
file, which contains all important variables and is read in the beginning of your workflow.

#### Running your Docker container
If your image name from step "Exporting a Workflow in KNIME" was called ```openms_tutorial_workflows:0.1```, 
it is sufficient to do:
```
(sudo) docker run openms_tutorial_workflows:0.1
```
This will first print warnings about not finding an available display for the KNIME GUI
and then switch to batch mode and run KNIME headless.

#### Passing variables to the docker run command
You can pass the workflow that you want to run variables for it and mount local folders into the docker container.
To mount a local folder onto a given path in the docker container, use the `-v` flag of `docker run`:

```(sudo) docker run -v local_folder:path_in_container openms_tutorial_workflows:0.1```

Passing values to previously exposed variables with names `varname1` and `varname2` of a workflow can be done using:

```(sudo) docker run openms_tutorial_workflows:0.1 varname1=value1 varname2=value2```

Frequently, both mounting and variable passing is desired and we use a command such as:

```(sudo) docker run -v local_folder:path_in_container openms_tutorial_workflows:0.1 varname1=value1 varname2=value2```