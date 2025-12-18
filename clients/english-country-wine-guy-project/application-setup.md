# Application Setup

This guide documents the process of setting up the infrastructure originally used on Generous Ape to syncronise orders and products from a Shopify Store to various other vendor stores. Below you can see a quick diagram of which application controls what part of the process.

[https://docs.google.com/drawings/d/1IR-W84Zn7kn3ExUtovdWoTLvBJEoSwS\_NvcMa17ryKk](https://docs.google.com/drawings/d/1IR-W84Zn7kn3ExUtovdWoTLvBJEoSwS_NvcMa17ryKk)

## Database Server

The first step is to setup a new **Database** within Digital Ocean. In order to do this you need to log in on Digital Ocean via the **contact@creode.co.uk** google account.

From there, in the sidebar select **Databases**.

<figure><img src="../../.gitbook/assets/CleanShot 2022-11-22 at 11.51.00.png" alt=""><figcaption><p>Select Databases from the Left Hand Sidebar once logged in.</p></figcaption></figure>

Once loaded, click the **Create Database** button and follow through the steps to setup a new **MySQL** database. Ensuring that the server is based in **London**, the database has a distinctive name we can easily recognise and any tags associated.

<figure><img src="../../.gitbook/assets/CleanShot 2022-11-22 at 11.51.47.png" alt=""><figcaption><p>Press the <strong>Create Database</strong> button in the top right hand corner.</p></figcaption></figure>

Once that has been configured, you may be prompted to see the credentials for the database server and configure **Trusted Sources**. We will come back to this later. For now try to download the CA Certificate from Digital Ocean, as this will be required in order to connect later.

## Sentry Setup

In order to help with debugging for this application, it would be best to setup a new **Sentry** project to report errors into. The setup for this is pretty straight forward, head over to [https://sentry.io](https://sentry.io) and login using your Google Account.

Once logged in click on **Projects** in the sidebar and click **Create Project** on the top right hand corner.

<figure><img src="../../.gitbook/assets/CleanShot 2022-11-22 at 13.25.08.png" alt=""><figcaption><p>Click <strong>Projects</strong> in the sidebar then <strong>Create Project</strong> on the right hand side.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/CleanShot 2022-11-22 at 13.25.27.png" alt=""><figcaption><p>Then Click on the <strong>NodeJS</strong> icon when picking a platform.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/CleanShot 2022-11-22 at 13.25.44.png" alt=""><figcaption><p>At the bottom of the page, make sure you give the project a sensible name.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/CleanShot 2022-11-22 at 13.26.04.png" alt=""><figcaption><p>Finally keep a note of the DSN, this will be used in a later step to configure the application to use it.</p></figcaption></figure>

## Cloudways Setup

Login to the CloudWays control panel and create a new Server. From there, add 2 new applications, one for the **Vendor Interface** and another for the **Entity Sync** applications.

Then head over and configure the applications within DeployHQ and for each one setup a **.env** file. You can find the environment variables below, along with descriptions for how they will be used.

### Vendor Interface

Used for pushing orders over to Vendor Stores and having a frontend Shipping Platform to allow Vendors to schedule pick ups of Parcels.

#### Syncronise Orders Cron Jobs

To syncronise orders you need to make a request off to the Vendor Interface application by running the **/cron** url.

In order to automate this process, I'd suggest just setting up a cron job in CloudWays to do this every minute. An example of this is below:\
`* * * * * curl https://<cloudways-app-id>.cloudwaysapps.com/cron`

#### Process Queue Jobs

Run command to process queue jobs:\
`* * * * * cd /home/master/applications/uwmxpfudhp/public_html && php bin/console app:run-tasks`

#### Environment Variables

| Variable Key   | Description                                                                                                                                                                                                                                                                                      |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| APP\_ENV       | Likely to be "**prod**" since it is the live app we will be configuring                                                                                                                                                                                                                          |
| APP\_SECRET    | <p>A 32 Character hash string, can be generated by running this in a terminal<br><br><code>php -r "print bin2hex(random_bytes(16));"</code></p>                                                                                                                                                  |
| DATABASE\_URL  | <p>A database connection string, this can be found by using the database credentials created with the Database Server. It needs to be in the following format:</p><p> <code>mysql://db_user:db_password@127.0.0.1:3306/db_name?ssl-mode=REQUIRED</code></p>                                      |
| CA\_CERT\_PATH | <p>This will be the path to the Digital Ocean Certificate which was mentioned above. You can just place that inside of the cert folder of the repository and reference the variable with:<br></p><p><code>/home/master/applications/&#x3C;app-id>/public_html/cert/ca-certificate.cer</code></p> |
| SENTRY\_DSN    | This can be obtained by setting up a new "**Symfony**" project within Sentry. Details of how to do this can be found above.                                                                                                                                                                      |

#### Vendor Setup

In order to connect vendors to this site, you need to override the following configuration file: `config/order_management.yaml`. This is filled in with an example by default but this doesn't cover every single website. To setup for different vendors you can use the following examples for each store type:

<table><thead><tr><th width="164">Store Type</th><th>Example</th></tr></thead><tbody><tr><td>Shopify</td><td><p>{VENDOR_NAME}:</p><p>  class: App\OrderManagement\Vendor\Shopify\Shopify</p><p>  fulfilment_key: {FULFILMENT_KEY}</p><p>  config:</p><p>    api_key: {API_KEY}</p><p>    api_password: {API_PASSWORD}</p><p>    store_url: {STORE_URL}</p></td></tr><tr><td>Magento</td><td><p>{VENDOR_NAME}: </p><p>  class: App\OrderManagement\Vendor\Magento2\Magento2</p><p>  fulfilment_key: {FULFILMENT_KEY} </p><p>  config:</p><p>    consumer_key: {CONSUMER_KEY}</p><p>    consumer_secret: {CONSUMER_SECRET}</p><p>    access_token: {ACCESS_TOKEN}</p><p>    token_secret: {TOKEN_SECRET}</p><p>    store_url: {STORE_URL}</p><p>    coupon: {FREE_SHIPPING_COUPON_CODE}</p><p>    payment_method: {PAYMENT_METHOD}</p></td></tr><tr><td>WooCommerce</td><td><p>{VENDOR_NAME}:</p><p>  class: App\OrderManagement\Vendor\Woocommerce\Woocommerce</p><p>  fulfilment_key: {FULFILMENT_KEY}</p><p>  config:</p><p>    consumer_key: {CONSUMER_KEY}</p><p>    consumer_secret: {CONSUMER_SECRET}</p><p>    store_url: {STORE_URL}</p></td></tr><tr><td>Squarespace</td><td><p>{VENDOR_NAME}:</p><p>  class: App\OrderManagement\Vendor\Squarespace\Squarespace</p><p>  fulfilment_key: {FULFILMENT_KEY}</p><p>  config:</p><p>    api_key: {API_KEY}</p></td></tr></tbody></table>

{% hint style="warning" %}
The {VENDOR\_NAME} property needs to match exactly with the Vendor name in the Shopify Store. This allows us to reference which store the order should be sent to.
{% endhint %}

### Entity Sync

Handles the syncronisation functionality of Product stock between vendors and the Main Shopify site. It also takes fulfilled orders from Vendor Stores and marks them as being fulfilled on the Main Shopify Store.

#### Environment Variables

| Variable Key   | Description                                                                                                                                                                                                                                                                                      |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| APP\_ENV       | Likely to be "**prod**" since it is the live app we will be configuring                                                                                                                                                                                                                          |
| APP\_SECRET    | <p>A 32 Character hash string, can be generated by running this in a terminal<br><br><code>php -r "print bin2hex(random_bytes(16));"</code></p>                                                                                                                                                  |
| DATABASE\_URL  | <p>A database connection string, this can be found by using the database credentials created with the Database Server. It needs to be in the following format:</p><p> <code>mysql://db_user:db_password@127.0.0.1:3306/db_name?ssl-mode=REQUIRED</code></p>                                      |
| CA\_CERT\_PATH | <p>This will be the path to the Digital Ocean Certificate which was mentioned above. You can just place that inside of the cert folder of the repository and reference the variable with:<br></p><p><code>/home/master/applications/&#x3C;app-id>/public_html/cert/ca-certificate.cer</code></p> |
| SENTRY\_DSN    | This can be obtained by setting up a new **Symfony** based project within Sentry. Details of how to do this can be found above.                                                                                                                                                                  |
| CRON\_KEY      | A unique string key which can just be generated and added. This will be used on the cronjob as a secret key that will be validated before triggering the job.                                                                                                                                    |

#### Syncronise Orders (Cron Job)

In order to run the cron job on the Entity Sync application, a `CRON_KEY` environment variable needs to be configured and added here.

Run the cron functionality to automate order fulfillment:\
`* * * * * curl http://<app-id>.cloudwaysapps.com/cron?key=<cron-key>`

#### Push Product Updates To Main Store (Cron Job)

This command will trigger to push new stock and pricing values back to the Main Store. We probably want to run this once per day (6am in the example below) but this can be configured by changing the cron job below.

`* 6 * * * cd /home/master/applications/<app-id>/public_html && php bin/console app:push-product-variants-to-shop`

#### Pull Products from Main Store (Cron Job)

This command is resposible for pulling products down from the Main Site and syncronises them with the database. It also will remove products from the Database which can't be syncronised.&#x20;

&#x20;`* 4 * * * cd /home/master/applications/<app-id>/public_html && php bin/console app:get-product-variants-from-shop`

#### Options Table

You need to add the following key/value pair to the options table:

_Default Product Location_

The default product location option is used when syncronising products back to the Main Shopify store. It is required because new stock quantities need to be placed at a given location to Syncronise.

`default_product_location` - Get this from your shopify store under Settings -> Location, then click on the location marked as "Default".

<figure><img src="../../.gitbook/assets/CleanShot 2022-11-23 at 13.05.18.png" alt=""><figcaption><p>Inside Settings -> Locations -> Click the default location</p></figcaption></figure>

The ID can then be found in the url bar after clicking it.

<figure><img src="../../.gitbook/assets/CleanShot 2022-11-23 at 13.06.33.png" alt=""><figcaption><p>Find the location ID as the last parameter in the url bar.</p></figcaption></figure>



_Default Courier Class_

This option determines which courier class should be used when sending order tracking links back to the Main Store.

Like the above this needs to be manually added and depends on the courier class installed.

`<courier name>_order_fulfillment_courier_class_name` - This will just be the name of a class within the `src/OrderFulfillment/Couriers` folder.

<figure><img src="../../.gitbook/assets/CleanShot 2022-11-23 at 14.32.58.png" alt=""><figcaption><p>Example of the File.</p></figcaption></figure>

## Configure New Digital Ocean App

The next thing required within Digital Ocean, is to setup a new **App Service**. This will house the NodeJS application which is responsible for the **Order Syncronisation** process. It will pull an order down from the connected Shopify Store and push them into the database ready to be synronised.

To get started, go ahead and click the **Apps** button in the left sidebar on the Digital Ocean Website, then click the **Create App** button in the top right.

<figure><img src="../../.gitbook/assets/CleanShot 2022-11-22 at 11.58.20.png" alt=""><figcaption><p>Click the <strong>Create App</strong> button in the top right.</p></figcaption></figure>

From there, you will be taken to screen which takes you through the steps of connecting the source code. From here, you should select the **e-commerce-syncronisation/order-pusher** repository from GitHub.

<figure><img src="../../.gitbook/assets/CleanShot 2022-11-22 at 11.59.36.png" alt=""><figcaption><p>Select the <strong>e-commerce-syncronisation/order-pusher</strong> repository.</p></figcaption></figure>

The next stage is for configuring Environment Variables. The environment variables you need to setup are as follows:

| Env Variable Key     | Env Variable Value Description                                                                                                                                                                                                          |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SHOPIFY\_API\_KEY    | The API Key for the Shopify Store from earlier step.                                                                                                                                                                                    |
| SHOPIFY\_API\_SECRET | The Secret Key for the Shopify Store from earlier step.                                                                                                                                                                                 |
| SHOP                 | Name of the Shopify store to link to withouth trailing slash or protocol e.g. "**english-country-wine-2.myshopify.com"**                                                                                                                |
| HOST                 | The url for the current App - may need to fill this in after but it will likely be something like: [https://generous-ape-shopify-order-sync-5rsn9.ondigitalocean.app](https://generous-ape-shopify-order-sync-5rsn9.ondigitalocean.app) |
| DATABASE\_NAME       | Name of the database which was configured in the previous step                                                                                                                                                                          |
| DATABASE\_USER       | Database Username, which was configured in the previous step                                                                                                                                                                            |
| DATABASE\_PASSWORD   | Database Password, which was configured in the previous step                                                                                                                                                                            |
| DATABASE\_HOST       | Database Host, which was configured in the previous step and will be something like: **order-sync-database-do-user-8324262-0.b.db.ondigitalocean.com**                                                                                  |
| DATABASE\_PORT       | Port Number for the database, which was configured in the previous step.                                                                                                                                                                |
| DATABASE\_DIALECT    | Use "**mysql**" since we set this up in the Database Step.                                                                                                                                                                              |
| SENTRY\_DSN          | The DSN of the newly configured Sentry Application.                                                                                                                                                                                     |
| NODE\_ENV            | Use "**production**" since it this will likely be a prod app.                                                                                                                                                                           |

## Run Database Migrations

In order to trigger database migrations, they need to be ran in the following order on each environment via the following commands:

### Order Pusher

`npx sequelize-cli db:migrate` - Trigger this from within the Console Section of the app.

### Vendor Interface

`php bin/console doctrine:migrations:execute` - Trigger this after a composer install and within the root of the project.

### Entity Sync

`php bin/console doctrine:migrations:execute` - Trigger this after a composer install and within the root of the project.
