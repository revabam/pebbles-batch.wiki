# Batch Service

The Batch Service application for the Pebbles Microservice Ecosystem. Provides an API for viewing, editing, and adding to the Batch tables. Batches have an id, name, start date, end date, and a single batch is associated with a calendar curriculum and a trainer.  

## End Points

### GET /batches 
Gets all of the Batch objects in the database.

### GET /batches/{id} 
Gets a single Batch object with the specified ID.

### GET /batches/name/{name} 
Gets all of the Batch objects in the database with the name that gets passed in as a parameter.

### GET /batches/trainer/{trainerId} 
Gets all of the Batch objects associated with the specified ID.

### POST /batches 
Adds the Batch object in the request body to the database.

### PUT /batches 
Checks if the Batch object in the request body matches with a Batch object in the database, and if it does it updates the database object with the fields from the request body object. Otherwise it returns an HTTP status code of 404.

***

![BatchERD](https://docs.google.com/drawings/d/e/2PACX-1vRZtoV9jHH3d98al-R64dzOUo4WR0vR0RgabI2P41OHu4pZxpHTOt7YuptN0SkSjfOHWfhMbYsnCr0I/pub?w=960&h=720)