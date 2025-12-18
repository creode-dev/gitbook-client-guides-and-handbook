---
icon: vial
---

# Testing Plan

**Live site:** [**https://www.norty.com/**](https://www.norty.com/)

**Staging site:** [**https://phplaravel-1157251-4696265.cloudwaysapps.com/**](https://phplaravel-1157251-4696265.cloudwaysapps.com/)

{% hint style="info" %}
This testing plan is subject to change as features are added / removed.
{% endhint %}

***

## The Hub

### Uploading an Asset

Hub Assets are added via the Nova CMS dashboard. The login details are in our password manager.&#x20;

{% hint style="info" %}
Once logged into the Nova Dashboard, you can use the [User Manual](https://www.norty.com/nova/documentation/asset-management) to help with creating Folders and Assets.
{% endhint %}

{% stepper %}
{% step %}
### Create a folder

Navigate to `/nova` and click on **Folders** under the '_Hub_' section in the sidebar.

Create a folder with no parent folder. This will make it easier to find the folder in the Hub.
{% endstep %}

{% step %}
### Upload an asset

Click on **Assets** under the '_Hub_' section in the sidebar. Create an asset and assign it to the new folder created in step 1.
{% endstep %}

{% step %}
### Check the Hub

Visit `/hub` to check if the folder is visible on the grid of folders

Then visit `/hub/browse` and make sure you can see the asset in the folder you created.
{% endstep %}
{% endstepper %}

## Products

These tests can only be performed if a user is logged in.&#x20;

Navigate to `/login` and use the details in our password manager.

### Filters

{% stepper %}
{% step %}
### Use Product Filters

Navigate to `/products` and select a couple of filters from the sidebar (Product Type, Ranges, Primary Colour etc.).
{% endstep %}

{% step %}
### Check Results

Check the products that have been returned match the filters you have applied.
{% endstep %}

{% step %}
### Clear Filters

Click the '**Clear all**' button at the top of the filters in the sidebar.
{% endstep %}
{% endstepper %}

### Search

The search bar can find products using:

* Colour Names
* Product Style Codes
* Product Titles

to name a few.

Use the above search criteria to check the search bar functionality.

For example:

To search using a product style code use - **AC001**

To search using a Product Title use - **Polo**

etc...

### Product Page

From the products page, click on any product to visit it's product page.

From here, click on a swatch (colour) and choose a size. When choosing a swatch, the product image should change to reflect the colour you have selected.

## Wishlist

To start testing the wishlist you need to be on a product page (like above).

{% stepper %}
{% step %}
### Add a Variant to the Wishlist

Choose a colour and size and click '**Add to wishlist**'. Only when a colour and size has been picked, will the '**Add to wishlist**' button be clickable.&#x20;
{% endstep %}

{% step %}
### View the Wishlist

Once a variant has been added to the wishlist, a banner will appear at the top of the page prompting you to visit your Wishlist. From that banner, click '**View Wishlist**'.&#x20;
{% endstep %}

{% step %}
### Download the Wishlist

Scroll down to the bottom of the page. Click the '**Download**' button. A PDF file should have been downloaded and you should have been redirected to a thank you page.
{% endstep %}
{% endstepper %}

## Forms

At the time of writing, the Norty.com website is using embedded HubSpot forms for the contact form and newsletter sign up form.

The only thing to test is if the forms are visible and can be interacted with.

The contact form is on the `/contact` page and the sign up form in the footer on all pages.&#x20;

## CMS Pages

Check a handful of CMS pages such as About Norty, News and Events, Leadership Team, FAQs for misaligned elements, missing images and any other issues.
