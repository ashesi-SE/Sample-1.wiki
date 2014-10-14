# Welcome!
Welcome to the Sample-1 wiki.   Sample-1 is a currency converting application written in Angular with Node.JS on the back end.    This documents the pieces of the product

# Scenarios
The core scenario:  The user is able to open a web address that displays the current exchange rate for the Cedi in US dollars; and dollars in US cedi's.  
  [Main Scenario](https://github.com/ashesi-SE/Sample-1/wiki/core-scenario---Exchange-Rate-Conversion-from-Cedi-to-Dollar#scenario-overview):  Open a web page and see the exchange rate.

# Customer
Our customer is a foreigner, likely from the US, in Ghana who is trying to keep a handle on expenses.

# Architecture

The architecture is a basic web application.  It uses [AngularJS](http://www.angularjs.org) on the front end for rendering and [NodeJS](http://www.nodejs.org) to store and manage information.   The exchange rate information is retrieved from a web service,   [OpenExchangeRates](https://openexchangerates.org/).   

See more in the [architecture worksheet](https://github.com/ashesi-SE/Sample-1/wiki/Architecture-Worksheet) 

# Deployment
Our application is deployed for its beta at heroku.   You can see the current work in progress at http://http://forex-companion.herokuapp.com/.   Read more about our [Deployment Architecture](https://github.com/ashesi-SE/Sample-1/wiki/Deployment-Architecture)