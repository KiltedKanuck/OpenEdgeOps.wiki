# Build Sports App using Gradle (OEDF)
This section will describe how to compile ABL files, unit test using ABLUnit, and package PAS for OpenEdge artifacts.
## Requirements for this activity
1. OpenEdge installed with `Progress Dev AS for OE` license
2. JDK (should already be present as a requirement for the OpenEdge installation)
1. Git client
1. VSCode editor

Note: These are already installed on the Windows VM provided.
## Steps
### Log in to the Windows VM
1. Contact the hosts to get the VM details,
   - RDP file
   - Authentication password
2. Double-click on the `*.rdp` file and log in using the authentication password

### Clone the GitHub project
1. Open a `Command Prompt` terminal and navigate to the folder `C:/Users/Administrator/work`
    `cd C:/Users/Administrator`
2. Create a folder named `work` and navigate to this folder
    ```
       mkdir work
       cd work
    ```
3. Clone GitHub repo
    ```
    cd OpenEdgeOps
    git clone https://github.com/KiltedKanuck/OpenEdgeOps.git 
    git checkout sports-app-base
    ```
### Import Sports app in PDSOE
    - Open a `Progress Developer Studio for OpenEdge (PDSOE)` workspace. (You can leave the workspace location to default location)
    - Import the project in 
