## Project Description
Craft beer is already a huge industry and continues to grow rapidly. Demand for the most popular craft beers far outstrips their availability as the breweries struggle to keep up.

Beer drinkers who want to purchase cans of these beers have to either rely on the websites of the breweries or beer stores to update what they have available, or else try their luck by showing up and seeing what is in stock.

My project website will make it easier for beer enthusiasts to find the beer that they love, and discover new beers that match their tastes.

At its core the website is a repository of what beer is available where. Users will be able to curate a list of beers that they are looking for and be alerted when a beer on their list goes on sale nearby.

This is made possible by the users and store owners that update the website by reporting when a beer is available at a particular location. Store owners are incentivised by being able to alert paying customers when they get a new shipment of beer in. Regular users are rewarded for reporting the availability of a beer by earning points that are tracked on a leaderboard.

The website will allow users to import their beer wishlists and beer reviews from their profile on untappd.com, a popular beer rating website.

DomainObjects:
Beers, Locations, Reviews

Users:
Collector, LocationOwner, Reporter

### Collector:
Goals:
* Find where to buy a specific beer
* Find a recommendation for a new beer to try
* Review a beer that you tried

User interactions:
* A Collector can see what Beers a different Collector has reviewed
* A Collector can see what other Locations a LocationOwner owns

DomainObject interactions:
* A Collector can add a Review to a Beer
* A Collector can see what Beers are available at a Location
* A Collector can follow a Location to be alerted when they get new Beer


### LocationOwner:
Goals:
* Report that you just got a new shipment of a rare beer to sell
* Report that you have run out of stock of a particular beer
* Confirm or deny the reports by other users that you have a particular beer in stock

User interactions:
* A LocationOwner can forbid a Reporter who is making false reports from making additional reports
* A LocationOwner can send a message to all Collectors who follow their Locations

DomainObject interactions:
* A LocationOwner can confirm that they have a Beer in stock
* A LocationOwner can read the Reviews of their Location to get feedback

### Reporter:
Goals:
* Report the beers that were available at the location you are visiting
* Report that a beer that is listed as available at a location was not in fact available
* Check your ranking on the leaderboard

User interactions:
* A Reporter can compare their stats to another Reporter
* A Reporter can view Collectors who have thanked them for their reports

DomainObject interactions:
* A Reporter can add a Beer to a Location
* A Reporter can add a new Location that isn't on the website yet

### Beer:
DomainObject interactions:
* A Beer can have many Reviews from different users.
* A Beer can be located at many different Locations.

### Location:
DomainObject interactions:
* A Location can have many Beers available at it.
* A Location can have many Reviews from different users.

### Review:
DomainObject interactions:
* A Review can be applied to a Beer.
* A Review can be applied to a Location.
