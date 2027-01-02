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

## Setup
1. Install all the tools above
2. Create a platform GitHub repository to the argocd and the templates `https://github.com/Emmy-github-webdev/org-software-template.git`
3. register the platform repository in Argo CD
4. Populate the Platform repo with the infrastructure and template folders/files needed `infrastructure/argocd/applications`
5. Setup Crossplane folder structure and the content in the platform repository.
- `infrastructure/crossplane/providers/k8s-provider.yaml`
- `infrastructure/crossplane/provider-configs/k8s-provide-config.yaml`
- `infrastructure/crossplane/xrd/xrd.yaml`
- `infrastructure/crossplane/compositions/local-cluster-composition.yaml`
- `infrastructure/crossplane/functions/function.yaml`
6. Add the software template