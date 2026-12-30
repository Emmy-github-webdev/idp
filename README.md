# idp

## Install Backstage
1. Create the backstage folder directory - `mkdir backstage-application`
2. Pull node:20 for the Docker installation - `docker pull node:20`
3. Change directory to the folder directory and run the docker container - `docker run --rm -p 3000:3000 -p 7007:7007 -it -v "${PWD}":/app node:20 sh`. This mount docker volume in the host
4. Check the working directory - `pwd` you should see /app
5. Install backstage - `npx @backstage/create-app@latest`
6. Change directory to the directory and `ls`