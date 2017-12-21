## Prerequisites
- docker
- A Dockerfile for a base image of KNIME for your platform

Notes: On some systems, docker requires administrator rights to run. In this case KNIME will fail to 
export the workflow (when it tries to access the docker daemon) unless it is run with such rights. 
(e.g. ```sudo knime``` on Linux) 

### Set Up

#### Installing de.nbi CIBI extension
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
In the command below, replace "xx.xx" with your knime version and run:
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
4. Enter an image name with optional tag (tag is e.g. :0.1) for your workflow, e.g. ```fileinfo:0.1``` (name *must* be lowercase)
5. Click on "Finish"


#### Exposing variables of your workflow for access in headless mode

#### Running your Docker container
If your image name from step "Exporting a Workflow in KNIME" was called ```fileinfo:0.1```, 
it is sufficient to do:
```
sudo docker run fileinfo:0.1
```
This will first print warnings about not finding an available display for the KNIME gui 
and then switch to batch mode and run KNIME headless.

Notes: Accessing variables that were exposed in headless mode appears to have some issues.
In particular, it appears as if the desired interface is:
```sudo docker run fileinfo:0.1 my_integer,5,int```
to access a variable called "my_integer" of type "int" and assign it value "5".
However, this gives errors, maybe because a trailing newline is interpreted as a space.

A candidate for a workaround is:
```echo -n "my_integer,5,int" | sudo docker run test```
which runs without errors and may achieve the desired result.