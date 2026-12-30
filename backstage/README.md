# [Backstage](https://backstage.io)

This is your newly scaffolded Backstage App, Good Luck!

To start the app, run:

```sh
yarn install
yarn start
```

## Backstage software Catalog
To register a Backstage catalog,
1. Create a private github repo for python-app with python gitignore file
2. Clone the python-app github repo and open it in IDE
3. Create the folder structure
python-app
|
|
|---backstage/
|
|---src/
|
|---.gitigore
|
|---Readme.md

src/app.py
```
from flask import Flask

app = Flask(_name_)

@app.route("/")
def hello();
  return "Hello from python-dummy!"

if _name_ == "_main_":
  app.run(host="0.0.0.0", port=8080)
```

backstage/catalog-info.yaml
```
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: python-app
  description: Python micro-service. annotations
  annotations:
    backstage.io/source-location: url:python-app_github_https_url
    github.com/project-slug:githube_username/python-app
spec:
  type: service
  owner: development
  lifecycle: experimental

```
4. Push the changes to github
5. Copy the catalog-info.yaml file url from github
6. move to the backstage portal and create new catalog
  - Click create catalog
  - Register existing component
    - URL - Add the catalog-info url
    - Click analyze
    - Click import
    - Click view component 

## Backstage TechDocs
1. Open the repository
2. create additional directory `python-app/docs/index.md`. doc is the default directory that Backstage can pick any file
3. Add the documentation, in this case a dummy one
```
# Dummy Python App

A simple Python application to demostrate project structure, setup, and usage instructions

---

## Overview

This project is a **dummy Python app** built to showcase:

- Project folder structure
- Virtual environment setup
- Dependencies management using `requirements.txt`
- Basic Python script execution
- Example unit tests

---

## Project Structure
```
4. Create `python-app/docs/application-architecture.md`

```
### TODO

## Python application archtecture placeholder
```

5. Create `python-app/docs/application-architecture-deepdive.md`

```
## TODO

### Python application archtecture deep-dive placeholder
```
6. In the aopplication source code repo, create `mkdocs.yaml`

```
site_name: "Python-app"
site_description: "Main documentation for dummy Python application"
repo_url: python-app_repo_url
edit_url: edit/main/docs

plugins: # Plugin that we will use to convert the .md to .html
  - techdocs-core

# For sidebar navigation on https://backstage.io, see `microsite/sidebars.js`
nav:
  - Overview:
    - Getting started?: "index.md" # Mention the .md file location here
  - Application Architecture:
    - App archtecture overview: "application-architecture.md"
    - App architecture deep-dive: "application-architecture-deepdive.md"
```
7. Add backstage.io/techdocs-re: url:pthon-app-github-repo-url. ## To enable Techdocs in Backtage for the application
8. Follow TechDocs getting started to update the Backstage backend and frontend.

## Backstage Template

### Pre-requisite
Backstage software templates create source code, so your Backstage application needs to be set up to allow repository creation.
1. Ensure github action for Template is installed and have `backend.add(import('@backstage/plugin-scaffolder-backend-module-github'));`enabled at backend
2. Ensure Github token is set in app-config.yaml
3. Create a new gitHub repository for software template
  - name: org-software-template
  - visibility: private
  - Add readme file
  - create the repo
4. clone the repository and make the following changes
- create the structure. In this case for Python template. if you need mutiple template, you have to create sub directory for each template
```
python-service-template/
|
|--template.yaml
|
|-- template/
    |
    |--test-file.test
    |--docs/
    |--src/
    |--catalog-info.yaml
    |--mkdocs.yaml
```
_test-file.test_
```
My templated file {app-name}
```
- Copy all the content from our Python-app to the template directory of the org-software-template repo. This is a learning guild. Use the required source code structure in alignment with the developer.
- Follow Backstage documentation on how to write Software template
- Push the changes to GitHub repo
5. Update the Backstage `app-config.yaml` to know where to fetch the template from

## Docker
docker run -it -p 7007:7007 --env-file .env backstage