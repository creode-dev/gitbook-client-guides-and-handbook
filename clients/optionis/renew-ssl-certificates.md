---
description: (UK fast servers)
---

# Renew SSL certificates

### Introduction

Currently we have **26 Let’s Encrypt** certificates installed on the UK Fast server covering all the live and staging domains. The installation and upgrades of Let’s Encrypt certificates are managed by a command line tool called **CertBot.** Certbot is a free, open source command line based software tool for automatically using Let’s Encrypt certificates on manually-administrated websites to enable HTTPS.

Each certificate is valid for 90 days only and needs renewing before it expires.

Certbot uses a number of different commands (also referred to as “subcommands”) to request specific actions such as obtaining, renewing, or revoking certificates.

The Certbot client supports two types of plugins for obtaining and installing certificates: authenticators and installers.

Authenticators are plugins used with the certonly command to obtain a certificate. The authenticator validates that you control the domain(s) you are requesting a certificate for, obtains a certificate for the specified domain(s), and places the certificate in the /etc/letsencrypt directory on your machine. The authenticator does not install the certificate (it does not edit any of your server’s configuration files to serve the obtained certificate). If you specify multiple domains to authenticate, they will all be listed in a single certificate. To obtain multiple separate certificates you will need to run Certbot multiple times.

### Current Configuration

We previously had an automatically renewing Cron job installed on the server which is supposed to renew certificates automatically however due to the nature of this server and replication, we ran into some issues previously where the renew process didn’t complete on its own and left some configuration errors on the server. These errors were to do with non existent challenge files. We have since cleared the references of these non existent files from each vhost file and in theory the Cron job should work but this remains to be seen and it is advisable to keep an eye on it and renew manually where possible.

### How to renew certificates manually on UK Fast server

1. SSH into the server running as a user with sudo privileges i.e. root user
2. Run `apachectl configtest` to make sure Apache is running error free, certificates will not be renewed if there is any error in Apache configuration. When this is successful you should see a `Syntax OK` message from the terminal.
3. Run `certbot certificates` command to view a list of all the certificates installed on the server
4. Now renew each certificate manually by following this process below:
   1. Replace domain1.com with the certificate name in the command below for each domain
   2. Run commands without the commas around them
   3. Run `certbot renew --cert-name domain1.com --dry-run`
   4. Make sure the dry run completes successfully
   5. Now run the same command without the –dry-run switch i.e. `certbot renew --cert-name domain1.com`
   6. If the process completes without any errors
      1. Now run `apachectl configtest` to make sure everything is working as expected
      2. Finally run `systemctl reload httpd`
      3. This will reload the httpd service
      4. Please do not use any other commands to reload or restart any services, this will bring the server down. Always double check with the UK Fast support if in doubt
      5. If the process fails, take a note of the error reported by `apachectl configtest` and fix any issues
      6. Repeat this process for each domain

Please note, the certificate name can be different from the domain name and each certificate might have multiple domains so double check to use the correct certificate name in your commands.

### Troubleshooting

#### When running apachectl configtest command, an error like below is showing:

`httpd: Syntax error on line 359 of /etc/httpd/conf/httpd.conf: Syntax error on line 2 of /etc/httpd/conf.d/staging.portal.brianalfred.co.uk.conf: Could not open configuration file /etc/httpd/conf.d/le_http_01_challenge_pre.conf: No such file or directory`\
\
The solution here is to remove the Include line from the provided apache configuration file that is causing the error. You may see a couple of these per file, one at the top for a challenge\_pre.conf file and another at the bottom for a `challenge_post.conf` file.\
\
These are there due to LetsEncrypt not correctly removing these from the apache configuration file due to failures with the renewal process.
