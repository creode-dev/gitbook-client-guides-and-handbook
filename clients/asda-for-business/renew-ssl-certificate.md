# Renew SSL Certificate

The SSL certificate on Asda For Business is managed via Azures "**App Service Certificate**" feature. You can find more details how this is setup here: [https://learn.microsoft.com/en-us/azure/app-service/configure-ssl-certificate?tabs=apex%2Cportal#buy-and-import-app-service-certificate](https://learn.microsoft.com/en-us/azure/app-service/configure-ssl-certificate?tabs=apex%2Cportal#buy-and-import-app-service-certificate)

Renewal for this certificate happens manually. In order to do it you can follow the steps outlined in this guide.

## Viewing Certificates

1. Login to the Azure portal by going [here](https://portal.azure.com/) and using the **dev@creode.co.uk** credentials in BitWarden.
2. Type in app cert at the top of the page in the search box and click "**App Service Certificates**" (see Fig 2.1 for more details).
3. From click the "**asda-for-business-prod**" certificate.
4. You will be greeted with an overview page like the one in "Fig 4.1".
5. If all is well you should see a green checkmark "**healthy**" next to the certificate
6. If this is not the case you may need to renew which is covered in the next section.

<div align="left"><figure><img src="../../.gitbook/assets/CleanShot 2023-02-28 at 11.56.29@2x.png" alt=""><figcaption><p>Fig 2.1 (App Certifcates Search)</p></figcaption></figure></div>

<figure><img src="../../.gitbook/assets/CleanShot 2023-02-28 at 12.02.41@2x.png" alt=""><figcaption><p>Fig 4.1 (Certificate details screen).</p></figcaption></figure>

## Verify the domain for the certificate

### Manual Renewal Method

You may encounter an error where the certificate needs additional verification. A large number of the verification methods for the certificate will require changes to DNS records which we do not have access to. Luckily there is a manual method we can use to do this by adding a verification key to the file system.

{% hint style="warning" %}
Domain verification is required every 395 days when the certificate is in pending issuance state (during renew or rekey).
{% endhint %}

To renew the certificate you can click the "**Requires verification**" text at the top of the "**Overview**" page or by clicking the "**Status**" button at the top, then clicking the "**Step 2: Verify**" link.

{% hint style="info" %}
You should currently be on the "**Overview**" page if you follow the steps in the "**Viewing Certificates**" section above.
{% endhint %}

On the verify page you will be greeted by a bunch of options, we want the manual method then the Key section at the bottom of the page. This requires the creation of a new "**godaddy.html**" file in the "**.well-known/pki-validation**" folder at the root of the website.

### Creating the Validation File

In order to create this file, Azure makes it easy by giving you the ability to add files to the site directly via it's Kudu tools. You can do this by going to the main "App Service" by clicking on the "**asdaforbusiness-product**" app service in the header bar.

<figure><img src="../../.gitbook/assets/CleanShot 2023-02-28 at 12.12.36.png" alt=""><figcaption></figcaption></figure>

From there click the "**Advanced Tools**" link in the sidebar menu. This will take you to the Kudu url.

<figure><img src="../../.gitbook/assets/CleanShot 2023-02-28 at 12.14.01.png" alt=""><figcaption></figcaption></figure>

From the top menu once you have gone to the "Advanced Tools" page, click on "**Debug Console**" then "**CMD**"

<figure><img src="../../.gitbook/assets/CleanShot 2023-02-28 at 12.15.30.png" alt=""><figcaption></figcaption></figure>

You will then be presented with a file explorer interface like the screenshot below, once that loads up navigate to site > wwwroot > .well-known > pki-validation.

<figure><img src="../../.gitbook/assets/CleanShot 2023-02-28 at 12.16.17.png" alt=""><figcaption></figcaption></figure>

Then using the "**+**" button at the top click the "**New File**" button and add the new "**godaddy.html**" file.

<figure><img src="../../.gitbook/assets/CleanShot 2023-02-28 at 12.19.08.png" alt=""><figcaption></figcaption></figure>

Once that has been created and named correctly, click the little pencil icon to the right of the file to edit it.

You want to paste the verification key into this file from the Manual guide seen in the "**Verify**" page described in the "**Verifying the Domain**" section of this guide, the save the file.

Once this is done verify you can see it by going to [https://www.asdaforbusiness.co.uk/.well-known/pki-validation/godaddy.html](https://www.asdaforbusiness.co.uk/.well-known/pki-validation/godaddy.html)

### Verify the Domain

Once this has been done navigate back to the certificate page and trigger a refresh of the certificate. You may get a warning requesting you to "**Sync the Private Chain**" which is covered in the next section if required.

### Sync the Private Chain

After doing the renewal process you may be greeted with a message on the Certificate overview screen which requests Syncing the private chain again. Just click the warning then in the popup on the right hand side click the Sync or proceed button and let it sync.

## Conclusion

After following the above steps in this guide you should now have renewed the certificate and be seeing the "Healthy" check on the "**App Service Certificate**". Upon navigating to the Asda For Business site you should also now see the certificate expiry has been updated with a later date.

The video below will show you how you can verify the new date in your web browser.

[https://share.vidyard.com/watch/1uUtvbYBvPvcHTxpvaqk5u?](https://share.vidyard.com/watch/1uUtvbYBvPvcHTxpvaqk5u?)

