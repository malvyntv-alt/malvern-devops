# Multi Stage Multi Agent

Set up a multi stage jenkins pipeline where each stage is run on a unique agent. This is a very useful approach when you have multi language application
or application that has conflicting dependencies.

The pipeline builds and runs a Java Hello World application with Maven, checks
the Node.js version, and runs a Python Hello World command. Each stage uses its
own Docker image.

## Run in Jenkins

1. Install the Git and Docker Pipeline plugins and configure a Linux Jenkins
   agent with Docker available to the Jenkins user.
2. Create a Pipeline job using **Pipeline script from SCM**, select this
   repository, and set the script path to
   `Jenkins-Zero-To-Hero-main/multi-stage-multi-agent-enhanced/Jenkinsfile`.
3. Run the job and check the console output for `Hello, World from Maven!` and
   `Hello, World from Python!`. The agent needs access to pull the Docker images
   and download Maven dependencies.
