# Deploying using Jenkins



In order to deploy the engie site to staging you need to click the following after being logged into Jenkins.

![](<../../.gitbook/assets/CleanShot 2022-03-08 at 09.49.52.png>)

1. engie-uk -> website -> master
2. In order to trigger a deployment, click on the "Build Now Button in the sidebar.

![](<../../.gitbook/assets/CleanShot 2022-03-08 at 09.55.04.png>)

### Caveats

One caveat we noticed is that the site will break if we try to push the branch with no changes. So before doing a deploment I would suggest we always make sure there are changes in the master branch before clicking the build now button. You will be able to see this within the stage view by the number of commits next to the stage.&#x20;

![](<../../.gitbook/assets/CleanShot 2022-03-08 at 09.57.18.png>)
