# Modifying Security Headers

The security headers on Royal Armouries have been implemented using a WordPress plugin called [HTTP Headers](https://wordpress.org/plugins/http-headers/).\
\
Because most security headers are implemented using the **.htaccess** file, there is an extra step needed to implement any changes to the security headers.&#x20;

{% hint style="info" %}
If this extra step (mentioned above) is skipped, your new changes will be overwritten by the .htaccess file in DeployHQ when a deployment is run.
{% endhint %}

### Step 1 - Make changes to plugin settings

Make change in plugin settings (as normal).

### Step 2 - Update .htaccess in DeployHQ

From the HTTP Headers plugin settings page, click **Manual Setup.**

<figure><img src="../../.gitbook/assets/Screenshot 2023-06-14 at 11.20.13 am.png" alt=""><figcaption></figcaption></figure>

The code that is displayed on this page is the updated .htaccess with your updated security headers.&#x20;

**Copy all the code on that page** and go to DeployHQ -> royalarmouries.org -> Config Files\
Then edit the live .htaccess file. &#x20;

Replace the existing security headers in the live .htaccess file with the updated security headers you copied from the HTTP Headers plugin settings page above.

<figure><img src="../../.gitbook/assets/Screenshot 2023-06-14 at 11.26.11 am.png" alt=""><figcaption></figcaption></figure>

Click **Update Config File,** then **deploy the project**. Now the .htaccess file on the server will be in sync with the .htaccess file in DeployHQ.
