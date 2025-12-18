# Ghost Inspector - testing

## Getting Started - How to Record a Test and Run Basic tests

Attached below is an introductory guide for how to record a test within Ghost Inspector. When recording a test, we should be doing so on Staging environments only, since these often have test integrations applied meaning live data does not get sent to the client and mixed in with real world orders or leads.

{% embed url="https://player.vimeo.com/video/327990623?h=a4eb0c7ced" %}
Guide on How To Get Started Recording a Test.
{% endembed %}

## Organising Tests

Within Ghost Inspector it can be rather easy to create messy up the test suites across individual clients. Therefore we have some specific requirements for where various tests should be placed to stay organised.

### Create a Folder For Each Website

Initially within Ghost Inspector each staging website should have its own folder. This keeps all the various tests we will be creating for a single client together.

<figure><img src="../.gitbook/assets/CleanShot 2022-12-02 at 10.38.14.png" alt=""><figcaption></figcaption></figure>

### Group User Journeys

Inside each client folder we should try to group sets of tests together. Looking at the above screenshot, you can see that on SJD, we group both the **Sole Trader** and **Limited Company** journies within a **Checkout** Folder. Other tests may be grouped by things such as Lead Forms which may contain things like **Refer a Friend** or the **Request a callback/contact** forms.

## Closing notes

Following the above 2 requirements will help us to create and maintain organised, easy to read test suites for our clients moving forward and hopefully assist with spotting some key issues for both project and maintenance work for all clients.



## Email template

We should email all clients to gather their key user journeys for their websites. However we should suggest the journeys we are covering and ask if they have any additional ones.

Suggested email:&#x20;

Dear client,

We are setting up some automated tests across our clients' websites as part of our automated testing suite. \
For your website \[enter website here] we will be testing the following journeys:&#x20;

* contact us form completion
* newsletter sign up
* adding item to basket
* homepage to checkout
* homepage to blog to article

Please let us know if there are any other key user journeys we should be capturing for testing purposes.

Many thanks,

\[name]
