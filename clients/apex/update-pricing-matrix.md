# Update Pricing Matrix

Every year or so Apex like to review the prices of their products. They may attach a document similar to the attached.

{% file src="../../.gitbook/assets/Fee Scale - Updated October 2022.xlsx" %}
Example copy of a pricing Matrix for Apex.
{% endfile %}

&#x20;A thing to note on the site is that there are infact two matrixes, one in PHP and the other in JavaScript.

## PHP

In order to do this update you just need to update the `$costs` array in following file with the new pricing values:\
`web/modules/custom/esop_appointments/src/Utilities/CostCalculator.php`

## JavaScript

The JavaScript file can be found here: `web/themes/custom/capita_esop_theme/src/js/calculate-appt-cost.js`

Both of these need to be updated in order to reflect accurate pricing on the website. The JavaScript functionality is used to determine pricing for the checkout whereas the PHP one is used to determine pricing for the widget on the homepage.
