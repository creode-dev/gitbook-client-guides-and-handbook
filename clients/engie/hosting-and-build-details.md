# Hosting and Build Details

### Framework/Built With

The site is running Drupal 9.

### Repository

The site is being managed by the client on the following gitlab repository ([https://gitlab.tooling.myoddcloud.com/engie-uk/website/-/tree/master/web](https://gitlab.tooling.myoddcloud.com/engie-uk/website/-/tree/master/web)). This is a self hosted Gitlab instance which is maintained and managed by the client. In order to access it you will need to be on either the WireGuard or External VPN. Login details for Engie's gitlab is registered in LastPass under the contact@creode.co.uk email address.

The repository must be cloned using https since Engie block the ability to manage the repository using SSH.

### Database

A local database for this project can be found in the Engie Folder on LastPass. Password for the zip directory is also stored within the LastPass entry.

### Deployment

Deployment to the Engie site is managed by Jenkins ([https://jenkins.tooling.myoddcloud.com/login](https://jenkins.tooling.myoddcloud.com/login?from=%2F)). Because of the nature of the build, anthing which needs deploying to staging will need to go into the master branch and the pipeline on that branch will need to be ran within Jenkins. This workflow essentially means that only one change can ever be on staging at one time and once that change has been approved it can go to master. Once that has been done we can then move onto the next ticket.

Login details for Jenkins can be found inside LastPass under the username **olofts**.  More details about Jenkins setup can be found here:&#x20;

{% content-ref url="/broken/pages/J2NbVpZlkGxI8LlpS5WB" %}
[Broken link](/broken/pages/J2NbVpZlkGxI8LlpS5WB)
{% endcontent-ref %}

### Hosting

The site is being hosted and managed by the client on AWS. Creode have no direct access to the server itself so any support requests which are server related will need redirecting to the account manager to be pushed to Engie's IT team.

### Environment URL's

Staging: [https://engie-uk-stg.dsa-noprod.myoddcloud.com/](https://engie-uk-stg.dsa-noprod.myoddcloud.com/)\
Live: [https://engie.co.uk](https://engie.co.uk)

### DNS

The DNS is managed entirely by the client and any changes will need to go through their IT Dept.
