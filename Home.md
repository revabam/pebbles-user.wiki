# Welcome to the pebbles-user wiki!
The User Service application for the Pebbles Microservice Ecosystem.  Provides an API for creating, viewing and editing a user in the database.

## End Points

### GET /users
Gets all of the user objects in the database.

### GET /users/{id}
Gets a single user object with the specified ID.

### POST /users
Adds the user object in the request body to the database.

### PUT /users
Checks if the user object in the request body relates to a user object in the database, and if it does it updates the database object with the fields from the request body object.  Otherwise, it returns an HTTP status code of 404.

***

## Entity Relationship Diagram
![BatchERD](https://docs.google.com/drawings/d/1L0q63fTDfqmgZ9hm2gi8ipjwXr9XavHIdW1Q0LTG51g/edit)