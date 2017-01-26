# Popular Web

## Background
"Popular Web" is a web application project aiming to create a central browsing website that connects to the most popular media platforms' APIs and displays their most popular content in a searchable manner.
## Literature Review
There are many websites providing similar futures except most of these rely on their own content creators and manual updates. Our goal is to be completely automated and simplistic.
## Project Proposal
The project will consist a database, web server, and web site. Web server will periodically run background jobs that will query desired information from APIs and populate the database with the proper content links. Then it will dynamically generate web pages for the web site according to user request.

One of the main deliverable for the project is the user interface design. Since we are aiming to present many types of media content in a collective way, it will be challenging to come up with a consistent design that will consider differences between these contents. It can be very limiting if the differences between APIs are not foreseen in terms of scalability.

Through the four months time frame, we are planning to have 2 releases. First release will consist a working prototype with connection to 2 APIs offering different types of content. Second release will be spent on getting more APIs integrated and improvements on performance and interface design.

As web technologies moving towards to cloud infrastructures it is decided that we will host the application on the PAAS platform Heroku and with MEAN software bundle as development platform.
## Architecture
![architecture](http://i.imgur.com/KrjsYfo.png)

