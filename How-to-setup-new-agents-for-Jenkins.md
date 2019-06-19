# General
TODO

## Non-docker agents (e.g. persistent VMs or physical machines)
Go to the [agents](https://abibuilder.informatik.uni-tuebingen.de/jenkins/computer/) overview in Jenkins.
Click "New Node". Usually select Static Agent. Give it a name ${physical location}-${hostname w/o domain}_${OS plus major.minor version}_${connection type}. E.g. ekut-abibuilder8_win10_ssh for a PC at Eberhard Karls Uni Tübingen, named abibuilder8 with Windows 10, expected to be connected via SSH. Alternative connection would be Java Web Start.
Click OK. Make the configuration according to the OS in the following.

### Windows

Install:

* Java: For now best is RedHat Java 8
* Doxygen >= 1.8.14
* CMake >= 3.12
* GhostScript (you have to install the 32bit version or copy and rename the exes after install to gswin32c)
* Basic Miktex with „install additional packages on-the-fly“
* 7zip
* Qt 5 with the online installer. You only need the libraries for the VS versions you (will) install
  * Remember the folder where you install: Suggested: C:\dev
  * It will create subfolders: C:\dev -> Qt -> 5.X.X (depending on the version(s) you choose)
* VS (e.g. Community) >= 2015.
  * Note: Specifying toolsets is not yet supported by our build scripts. You have to install multiple VSs if you
want to build with different MSVC compilers. In the future you could select just multiple toolsets during
VS installation and select the right one with CMake „-T“ option. For now the VS versions build with their
default compilers: VS2017 builds with MSVC 14.1, VS2019 with MSVC 15 and so on. I know, bullshit. Remember
for "older" versions (e.g. if boost or Qt don't support the newest VS yet, you need to sign-up at MS to download..)
  * In the VS install dialog: Choose as additional software:
    * Git for Win
    * Python 3
    * Note: you can also install them separately

Careful!!!! If you install WSL (Win subsystem for linux), EVEN IF YOU PUT GIT BASH ON TOP OF THE PATH,
the shitty Jenkins remoting API won’t find the Git Bash anymore (it always uses the C:/Windows/system32/bash then).
And our scripts are untested with WSL. I know, this is bullshit.

Search in System settings: „Add optional features“:
Add new feature -> OpenSSH Server

Open PowerShell as Admin:
```powershell
Start-Service sshd
# OPTIONAL but recommended:
Set-Service -Name sshd -StartupType 'Automatic'
# Confirm the Firewall rule is configured. It should be created automatically by setup.
Get-NetFirewallRule -Name *ssh*
```

Add everything important to the systemwide Path if the installers did not. E.g. Ghostscript is often missing.
Search in Settings for environment -> Edit System variables -> System variables… -> Add/Edit/..

Restart!

SSH to Jenkins host machine (Abibuilder4). SSH from there to the new machine with the builder user
to create a known_host entry and to check if it works. Try to execute bash for example and hope you get the Git Bash (says MinGW).

Go to Jenkins -> Configure Jenkins -> Nodes -> Add node 
Select „Start/Connect via SSH"
Select the builder account as login user
If your Jenkins root is not on the start volume (usually C:) then you need to add the volume you used as a prefix command and chain the following
implicit commands with „&&“ e.g.:
„D: &&“

At bit more to the bottom of the current configure node screen, go to Environment Variables and check it.
Add one. Name it QT_VERSIONS_PATH and give it the value to where you installed Qt (here: C:\dev)

TODO how to add Signing identity.

Remember, whenever you change variables, you have to COMPLETELY restart. I know.. bullshit.

### Linux
We actually have never added a non-docker linux slave yet but it should be straight-forward.
For most of the stuff you can just follow the build instructions.
For stuff like latex with packages and setting environment variables, follow our scripts in the build-scripts repo
or just try to let them do their magic. They assume mostly clean docker images though. Not sure what might go wrong.

### macOS
Setup a builder user.
Install Xcode (TODO check if really necessary)
Install Xcode developer command line tools
Install brew.
Install Qt with brew.
Brew should be modifiable by the builder user.

TODO finish

## Docker agents (currently only Linux supported)
We have a docker server registered as a "cloud" in Jenkins. Best to add an image to the registry of that docker server
(abibuilder3) and then to add an agent in the Jenkins General Settings way down under Cloud Agents.
Follow the settings of the others for now. TODO elaborate.

Note the image must include java, a ssh server and a jenkins user so that Jenkins can connect to it. See our templates (TODO make a private link somehow).
Make sure the entrypoint of the image allows an SSH connection to it.

