Monolith application is divided into several microservices:

* ads - main application that is responsible for publishing ads
* auth - service that is responsible for users authentication
* geocoder - service that is responsible for calculating coordinates

** Communication between services implemented through different such as: **

* HTTP
* RPC
* AMPQ

** Databases: **

* Postgres database for User
* Postgres database for Ads

** General architecture diagram: **

![architecture-diagram](https://user-images.githubusercontent.com/103500451/212632603-7de1ea46-e5bd-4b56-8312-cc686ded9366.png)
