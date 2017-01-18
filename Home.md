Welcome to the location-data-api wiki! This wiki explains setting up and running the project as well as the API documentation and routes.

## Origin
This project was started in Fall 2016 by Nick Crawford, a student at Kent State University, as an individual research project. The project is meant to build upon the [existing work](http://vis.cs.kent.edu/) from Dr. Ye Zhao and his research team. The goal of this project is to take the existing work from previous implementations and create a general framework for any research tool that uses location based data. This objective stems from the various research projects taking place at Kent State University and each projects need for a fast, powerful back-end system for loading location based data.

## About the Location Data API
The location data API acts as a middleware between your front-end UI application and the MongoDB. Having this middleware allows any developer to write a front-end application specific to their own needs with any language of their choice. By making all queries simple HTTP requests, we can decouple any front end application from the database and create a general purpose API for any project involving location based data.
