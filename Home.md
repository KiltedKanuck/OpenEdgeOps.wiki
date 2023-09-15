# Build Sports App using Gradle (OEDF)
This section will describe compiling ABL files, unit tests using ABLUnit, and package PAS for OpenEdge artifacts using Gradle and OpenEdge DevOps Framework (OEDF).

## Requirements for this activity
1. OpenEdge installed with `Progress Dev AS for OE` license
2. JDK (should already be present as a requirement for the OpenEdge installation)
1. Git client
1. VSCode editor

> :information_source:
**These are already installed on the Windows VM provided.**

## Steps
### Log in to the Windows VM
1. Get the Windows VM details from hosts,
   - VM Hostname 
   - Authentication password
2. Use the `Remote Desktop Connection` app to log in into the above VM as `Administrator` user

### Create your own GitHub project
1. Open [this GitHub repo](https://github.com/rahulk3010/pug2023OpenEdgeOps) in a browser and create a fork from it
    - For consistency use the default repo name
    - You can browse through the folders and files for a high-level understanding of the repo
2. Now let's get those projects into your VM for development. In the Windows VM, create a folder named `work` at the `C:\Users\Administrator` location
3. Open a `Command Prompt` terminal and navigate to the folder `C:\Users\Administrator\work`
4. Clone GitHub repo
    ```
    git clone <https-clone-url-to-your-github-repo> 
    ```
### Import Sports app in PDSOE
1. Open a `Progress Developer Studio for OpenEdge (PDSOE)` workspace
1. Import the project `C:\Users\Administrator\work\pug2023OpenEdgeOps\Sports`
    - Don't worry, if you see multiple compilation errors. The OpenEdge database connection is configured with the project yet
1. Let's create and start a Sports2020 database. Open `proenv` command line and type the below commands,
    ```
    mkdir db\sports
    cd db\sports
    prodb sports sports2020
    proserve sports -S 9876
    ```
1. Come back to PDSOE, create a Database connection profile (Window -> Preferences -> Progress OpenEdge -> Database Connections), and point to the `sports` database created above
    - You can use the below values and leave the other fields empty
      ``` 
      Connection name: con_sports
      Physical name: C:\OpenEdge\WRK\db\sports\sports.db
      Service/port: 9876
      ```
    - Click Next until you see the `Define Database Server Configuration` page. Make sure to check both the Auto-start and Auto-shutdown database server options
    - Click Finish -> Apply
1. Go to Project properties (Progress OpenEdge -> Database Connections) and attach the created Database connection to the project
1. Restart OpenEdge AVM (`<right-click-on-project>` -> Progress OpenEdge -> Restart OpenEdge AVM)
1. Clean and build the project (Project -> clean)
    - Check that the compilation errors will be fixed

### Develop and make changes to the Sports app
1. Open `Customer.cls` and navigate to the `count` method
1. Check references (Find References) for the variable `jsonParser` and rename it to `jParser` at all the places inside the `count` method
1. Run check syntax to confirm there are no compilation errors
1. Open `CustomerTest.cls` and run the ABLUnit tests
1. Check the export `ABL Web Application` 

> :question: **Should you automate these steps for any changes? Why? How?**

### Enable Gradle for the Sports project
1. Open VSCode and open the folder `C:\Users\Administrator\work\pug2023OpenEdgeOps\Sports`
1. Open a Terminal in VSCode
    - You can prefer Git Bash for a better interactive experience
1. Let's create a feature branch before we modify the project further,
    ```
    git checkout -b feature/enable-ci-cd
    ```
    > :information_source:
    In general, the `main` branch is restricted from direct commits. You will be able to make changes locally but will not be able to push directly to the remote GitHub repo. Therefore, as a best practice, one should always work on a feature branch and merge it to the `main` repo using a `Pull Request`.

1. Initialize a Gradle for the Sports project
    - Open `proenv`, navigate to the project root location and initialize Gradle
      ```
      cd C:\Users\Administrator\work\pug2023OpenEdgeOps\Sports
      progradle init
      ```
    - Press enter to keep the defaults for all of the options
    - Notice `build.gradle` file along with other Gradle files would have been generated. `build.gradle` file is the main build script where tasks are defined to do certain work such as compile, test, package, and so on.

### Compile ABL files in the app
1. Open `build.gradle` file and add the below code to apply OEDF plugin
    ```
    plugins { 
        id "progress.openedge.abl" version "2.2.1" 
    }
    ```
     