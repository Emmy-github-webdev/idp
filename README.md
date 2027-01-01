# Internal Developer Platform

---
## Overview
This project showcase self-service capabilities of IDP using platform engineering practices combining DevOps and GitOps Practices as well. The Backstage is running on Kubernetes with persistence. I created a template which will 
- Setup an application repository
- Set up the CI-CD pipeline
- Setup the infrstructure
- deploy the application on the infrastructure
- It will register the application in Argo CD.
So that when that application is used, developers can start working on it directly.

---
# Tools Used
- Crossplane 
- Backstage
- Kubernetes
- GitOps
- Argo CD
- Helm
- Gateway API
- Treafik

---
## Workflows
1. Developers log into the IDP with their GitHub account that is already configured
2. Developers passes parameter like App name, environment and launches the template which do two things
- Creates Application repository with the template and populates the repo 
  - Application code defined in the template
  - Dockerfile
  - Kubernetes manifest
  - GitHub Actions CI pipeline. This
    - Build docker image
    - Pushes the docker image to docker or image repository
    - Updates image tag placeholder in kubernetes manifest  with the actual tag which is registered to the Argo CD workflow for progressive deployment
- Connect to an existing platform repository which
  - Renders template skeleton/platform-repository/crossplane/caim.yaml and pushes it to infrastructure/crossplane/claims folder
  - Renders template skeleton/platform-repository/argocd/application.yaml and pushes it to infrastructure/argocd/backend/applications folder
  - Register the application in argo cd and deploy

## Install Backstage
1. Create the backstage folder directory - `mkdir backstage-application`
2. Pull node:20 for the Docker installation - `docker pull node:20`
3. Change directory to the folder directory and run the docker container - `docker run --rm -p 3000:3000 -p 7007:7007 -it -v "${PWD}":/app node:20 sh`. This mount docker volume in the host
4. Check the working directory - `pwd` you should see /app
5. Install backstage - `npx @backstage/create-app@latest`
6. Change directory to the directory and `ls`