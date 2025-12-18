# Site Deployment

Mail Finance has a very different workflow for deployment when compared to the other projects we have.

In order to handle deployments we create a new Merge Request from our feature branch to the master branch, within the MailFinance Github repository. On this Merge Request we need to tag in _**@bdenholm1**_&#x20;

<figure><img src="../../.gitbook/assets/CleanShot 2022-11-29 at 17.25.16.png" alt=""><figcaption><p>Create a new <strong>Merge Request</strong> on the <strong>MailFinance</strong> repository, tagging in <strong>Brian Denholm</strong>.</p></figcaption></figure>

Once this has been accepted by Brian, MailFinance will trigger a deployment to their [staging environment](https://uat.mailfinance.co.uk/).

From there we can carry out tests before it gets signed off by Mail Finance and deployment is handled by their IT team from there.&#x20;
