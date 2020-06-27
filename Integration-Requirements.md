## **Requirement Set Name**: Integration Requirements

## **Description**:

This document outlines the hiking website’s requirements for integrating with other systems.

## **Requirements**

### Hiking Data
1. The website will integrate with an external data source for information on different hiking trails
2. The external data should provide the following attributes for each hike:
> 1. Name of trail
> 2. Trail description
> 3. Trail length
> 4. Trail location
> > 1. Description (like Boulder, Colorado)
> > 2. Latitude
> > 3. Longitude
> 5. URLs of trail images
> 6. Elevation increase
> 7. Elevation decrease
> 8. Condition status (like All Clear)
> 9. Condition Details (like Mostly Dry)
> 10. Condition Date
> 8. Route type (such as “out and back”, “loop”, and “point to point”)
> 9. Status (such as open or closed)


### Map Data

1. The website will integrate with an external data source to show each hiking trail location on a map based on the latitude and longitude coordinates of the hike.

### Weather Data
1. The website will integrate with an external data source to provide the current weather and 7 day forecast for the each hiking trail’s regions.
2. The current weather data should include:
> 1. Current temperature
> 2. The day’s high and low temperature
> 3. % chance of rain
> 4. General weather description, such as sunny, cloudy, foggy
3. The 7 day weather forecast data should include the following information for the current day and subsequent 6 days:
> 1. Forecasted high and low temperature
> 2. % chance of rain
> 3. General weather description, such as sunny, cloudy, foggy

### Web Analytics Data
1. The website will integrate with an external service for tracking website user data, Google Analytics (GA).
2. To protect user rights and make the website compliant with EU’s General Data Protection Regulation (GDPR):

> 1.	The website will provide a privacy policy detailing user rights and data protection processes.
> 2.	The website will disclose the tracking of user data for web analytics to users
> 3.	The website will give users a way to opt out of web analytics data tracking.
> 4.	The website will block the GA tag for non-consenting users.
> 5.	Data sharing with Google products and services will be disabled.
> 6.	Remarketing and Advertising Reporting Features will be turned off.
> 7.	Session timeout will be set to 15 minutes.
> 8.	Analytics tracking will use a Client ID rather than a User ID (for tracking the same user across multiple devices).

