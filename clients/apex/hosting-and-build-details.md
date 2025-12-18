# Hosting and Build Details

## Basic Details

### Framework/Built With

This site is built using Drupal (8/9).

### Deployment/Repository

The site is being managed by the following gitlab repository ([https://gitlab.creode.co.uk/apex/apexprocessagent.com](https://gitlab.creode.co.uk/apex/apexprocessagent.com)) and deployment is done through DeployHQ

### Hosting

The site is hosted on an Azure App Service which is managed by Apex's Internal IT Team, we don't have access to it.

### DNS

The DNS is managed by the IT Team at Apex.

## Frontend

### Node

Site uses Gulp to build the js and sass within the theme.

Node version is: 8

As this is a really old project, ddev does not support a version this old within the container so you will need to install nvm on your machine using brew. You can find more details about this here.

You also need to install bower:\
`npm install -g bower`
