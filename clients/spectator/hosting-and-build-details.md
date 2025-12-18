# Hosting and Build Details

Spectator have a number of various sites which we have provided support for in the past. At the moment there are just a few more in depth tasks which we need to occasionally assist them with.

### Framework/Built With

The site is a PHP site running WordPress.

### Repositories

The site is being managed by the following gitlab repositories:

* TODO

### Deployment

Deployment is managed by DeployHQ for each of the projects.

### Hosting

The site is being hosted by Kumina, who are responsible for the site. You can get in touch with them using the "**creode-spec-kumina**" Slack channel.

Compared to what we are used to the hosting setup is a little more complicated. From what I can gather they appear to be running the sites using a Kubernetes setup (with Docker containers).

The sites are all installed on the same server and have access to a shared file system under the "**srv/shared**" folder on the server. This shared folder houses orders and promo files and is used to get the same file into most of the containers.

We can have access to view the existing filesystem via SSH / SFTP, the details of which can be found within LastPass under "**Spectator - Kubernetes Environment SSH**". In order to SSH into the server though you need to use your public key. If you cannot gain access and feel that you need to, send an email over to "**support+spectator@kumina.nl**" with a brief description and your SSH key.

### DNS

The DNS is managed by Spectator directly and we beleive it is done by Amazon's Route 53 service.
