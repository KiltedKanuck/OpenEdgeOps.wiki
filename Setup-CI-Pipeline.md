## Login to the Ubuntu VM
1. Get the VM details,
    - VM Hostname
    - PEM file
2. Open `Command Prompt` terminal and navigate to the directory where PEM file is located. Then run the below command
    ```
    ssh -i "<pem-file>" ubuntu@<hostname>
    ```
## Setup the GitHub runner
This is the runner where your CI pipeline will run. Let's configure and setup this runner.
1. Go to the GitHub repo page in a browser
1. Navigate to the `Settings` tab -> `Actions` -> `Runners`
1. Click on the `New self-hosted runner`
1. Select `Linux` on the `Runner image` section
1. Go to the Ubuntu VM terminal and perform the below steps
    ```
    cd /opt
    sudo mkdir actions-runner/
    sudo chown ubuntu actions-runner/
    cd actions-runner
    ```
1. Now, follow the steps from GitHub `Add new self-hosted runner` page
1. Confirm that the runner is added in GitHub (Settings -> Actions -> Runners)
1. Start the runner as a service
    - Check the `.env` file to have the variables
        - DLC
        - JAVA_HOME
    - Use the below commands
        ```
        sudo ./svc.sh install   // install the runner; only needed for the 1st time
        sudo ./svc.sh start     // then start it
        sudo ./svc.sh status    // to check status
        sudo ./svc.sh stop      // to stop the Gradle runner
        ```
Now you can start creating `Job` for your CI pipeline.

## Configure GitHub runner to access Nexus Docker repo
1. Navigate to `/home/ubuntu`
1. Copy and update the certificate for the Nexus repo. (Already created and placed in this directory)
    ```
    sudo cp nexus.crt /usr/local/share/ca-certificates/nexus.crt
    sudo update-ca-certificates
    sudo systemctl restart docker //restart docker
    ```
1. Test by trying docker pull one of the images from Nexus
    - `docker pull ec2-54-80-142-101.compute-1.amazonaws.com:9443/openedge-pasoe:12.8.0`

(Reference - https://docs.docker.com/registry/insecure/#docker-still-complains-about-the-certificate-when-using-authentication)

## Configure env variables and secrets
1. Configure the below secrets (`Settings` -> `Secrets and variables` -> `Actions`)
    ```
    - DOCKER_USER=<user-name>
    - DOCKER_PWD=<password>
    ```
1. Configure the below variables (click on the `Variables` tab)
    ```
    - APP_GROUP=<company-name>/<your-name>
    - APP_NAME=sports
    - APP_VERSION=latest
    - DOCKER_REPO_URL=ec2-54-80-142-101.compute-1.amazonaws.com:9443
    - NEXUS_URL=https://ec2-54-80-142-101.compute-1.amazonaws.com:8443/repository/PugChallengeMaven
    - OE_VERSION=12.8.0
    ```

## Create OpenEdge Compile Job
1. Open the GitHub checked-out folder in VSCode on the Windows VM
1. Create a file, `.github\workflows\development.yml`
1. Copy the below code and add it to the above-created file,
    ```
    name: Development
    run-name: ${{ github.actor }} is compiling our Sample App 🚀
    on: [push]
    jobs:
      compile:
        name: OpenEdge Compile Job
        permissions: write-all
        runs-on: self-hosted
        defaults:
          run:
            working-directory: ${{ github.workspace }}/Sports
        steps:
          - uses: actions/checkout@v3
          - name: Pull Dev PASOE Docker Image
            run: |
              docker login ${{ vars.DOCKER_REPO_URL }} -u ${{ secrets.DOCKER_USER }} -p ${{ secrets.DOCKER_PWD }}
              docker pull ${{ vars.DOCKER_REPO_URL }}/openedge-dev-pasoe:${{ vars.OE_VERSION }}
          - name: Running Gradle build in a Container
            run: docker run --rm -v ./:/psc/wrk/Sports/ -e APP_LOCATION=/psc/wrk/Sports ${{ vars.DOCKER_REPO_URL }}/openedge-dev-pasoe:${{ vars.OE_VERSION }}
          - name: Setup Python - needed by publish step
            uses: actions/setup-python@v4
            with:
              python-version: 3.8
          - name: Publish ABL Unit Test Results
            uses: EnricoMi/publish-unit-test-result-action/composite@v2
            if: always()
            with:
              files: ${{ github.workspace }}/Sports/build/test-results/test/*.xml
              check_name: Test Results - ABL Unit tests for Sports App
    ```
2. Commit and push to remote GitHub repo

Notice that this Job will get triggered. You can check the logs for the progress and what is happening as part of this Job.

## NEW STEP
- Copy and paste the entire content from here to your `.github/workflows/development.yml`  
    - https://github.com/rahulk3010/pug2023OpenEdgeOps/blob/sports-app-base-reference/.github/workflows/development.yml
   
## Create Build Docker Image for Sports App Job
1. From local VSCode, add the below code in the `deployment.yml` file
    ```
    // Refer `.github\workflows\development.yml` from the `develop` repo
    ```
1. Commit changes and push to remote

## Build Web UI app
1. Add the below code in the `deployment.yml` file
    ```
    // Refer `.github\workflows\development.yml` from the `develop` repo
    ```
1. Update the `serviceURI` in `webui\src\grid.js` file to point to the public IP of your GitHub runner instance
1. Commit and push to remote GitHub repo

## Deploy and test Job
1. Add the below code in the `deployment.yml` file
    ```
    // Refer `.github\workflows\development.yml` from the `develop` repo
    ```
1. Update `serviceURI` and `catalogURI` in `test-app-image\test\testCustomer.js` file to point to the public IP of your GitHub runner instance
1. Commit and push to remote GitHub repo

## Docker image security scan Job
1. Add the below code in the `deployment.yml` file
    ```
    // Refer `.github\workflows\development.yml` from the `develop` repo
    ```
1. Commit and push to remote GitHub repo

## Stage artifacts Job
1. Add the below code in the `deployment.yml` file
    ```
    // Refer `.github\workflows\development.yml` from the `develop` repo
    ```
1. Commit and push to remote GitHub repo

## Validate the running Sports App
1. Hit the Service URL `https://<deploy-machine-ip>:8811/Sports/rest/SportsService/Customer`
1. Hit the Web App URL `http://<deploy-machine-ip>:8080/

## Make changes to the App
1. Let the CI run
1. Validate the changes