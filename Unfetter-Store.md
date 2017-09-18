Unfetter Store repository contains all the code necessary to build the backend of Unfetter Discover.  Unfetter Store's repository contains multiple directories, each that builds its own Docker containers.  Each container code in this repository has some inherit direct access to the backend of Unfetter Discover, and thus is collected into this repository.

The core container, unfetter-discover-api, is the main REST interface code that exposes all data Create, Retrieve, Update and Delete functions of the Unfetter Discover data.

# The Unfetter Discover API
The REST interface is published when starting up Unfetter.  It is also published globally through [Swagger Hub](https://app.swaggerhub.com/apis/unfetter/unfetter-discover-api/0.3.0).

The API is [json-api](http://jsonapi.org/) based specification.  This is designed for quick interaction between the web frontend and the data backend.  It can also be used by external applications to directly access the Unfetter data.  

The data in Unfetter is built in the [Stix 2.x](https://stixproject.github.io/stix2.0/) format.  Eventually, a TAXII server will be added to support external data exchange.

# Unfetter Processor
description
data input types
# CTF Ingest
description
data input types
how to build your own