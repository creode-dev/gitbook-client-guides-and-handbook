# Amazon Shiptrack

## Project Background

The Tuffnells Shiptrack functionality is essentially used as a way for Amazon to retrieve tracking information from the Tuffnells API.

It's primary use is to allow Amazon to provide its customers with tracking information based on parcels sent out via 3rd Parties.

## **Application Structure**

Essentially the app is built using Laravel 8 and has a single POST based route located at ([https://shiptrack.tuffnells.co.uk/api/v1/tracking](https://shiptrack.tuffnells.co.uk/api/v1/tracking)) which is resposible for returning data directly from the Tuffnells API.

## Testing

In order to test the API route after an upgrade, ensure you are connected to the VPN and use [Postman](https://www.postman.com/downloads/) (or similar API software) by sending the following data over in a post request to your local url at the route described above:

```
<?xml version="1.0" encoding="UTF-8"?>
<AmazonTrackingRequest
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"										
	xsi:noNamespaceSchemaLocation="AmazonTrackingRequest.xsd"
>
	<Validation>
		<UserID>{{ _.userId }}</UserID>
		<Password>{{ _.password }}</Password>
	</Validation>
	<APIVersion>4.0</APIVersion>
	<TrackingNumber>{{ _.tracking_number }}</TrackingNumber>
</AmazonTrackingRequest>
```

{% hint style="warning" %}
From the above replace the placeholders marked with **\{{ \_.\<variable\_name \}}** with actual values.
{% endhint %}

{% hint style="info" %}
Simplest way to get a tracking number is to login to My Tuffnells site and extract a URN from this screen [https://my.tuffnells.co.uk/consignments/search](https://my.tuffnells.co.uk/consignments/search).
{% endhint %}
