## **Requirement Set Name**: Integration Requirements

## **Description**:

This document outlines the hiking website’s requirements for integrating with other systems.

## **Requirements**

### Hiking Data
1. The website will integrate with an external data source for information on different hiking trails
2. The external data should provide the following attributes for each hike:
> 1. Name of trail
> 2. Trail length
> 3. Trail difficulty
> 4. Dogs allowed?
> 5. Elevation change
> 6. Location
> 7. Parking availability
> 8. Route type (such as “out and back”, “loop”, and “point to point”)
> 9. Status (such as open or closed)


### Map Data

1. The website will integrate with an external data source to show each hiking trail location on a map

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
1. The website will integrate with an external service for tracking website user data, including:
> 1. Pages visited by each visitor
> 1. Duration spent on each page by each visitor (or should I say that integration with Google Analytics, Tag Manager, and Optimize are required?)
> 1. The website will disclose the tracking of user data for web analytics to users
> 1. The website will give users a way to opt out of web analytics data tracking
> 1. The website will be compliant with GDPR rules for tracking user data, including:
