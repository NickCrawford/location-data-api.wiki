Select a type of query to learn more:
+ [Circle Query](#circle-queries)
+ [[Rectangle/Square Query]]
+ [[Polygon Query]]

## General Info About Queries
### Specifying Database and Collection
Every query request requires the database name and collection name as the first two parameters:  
`/<db>/<collection>/...`
An actual example would look something like this:  
`http://localhost:8080/twitterdata/tweets/`
The above query will return the first 25 documents in the database and collection specified. This is a good way to test the data in the API.

### Within and Intersects
Every query is based on a geospatial geometric shape. When finding documents, the API can return results that either intersect a shape or results that are fully contained within the given shape.

#### Within
Using within will only return results that are fully contained inside the given geometry. This means that if you have a polyline stored inside the database and only one of its points was within the given region, that result will be ignored. To specify 'within', simply add `/within/` after the collection name in the http request.
#### Intersects
Intersects returns results that have a region or point that is found within the given query region. However, the entire result object does not have to be found within the query region. To use 'intersects', just add `/intersects/` to the http request after the database and collection name. 

## Circle Queries 
A circle query takes a latitude, longitude, and radius and returns all location objects within that radius.  
`/circle/<lat>,<long>/` If no radius is specified, a default radius of 100 meters will be used. This example will return all objects within 100 meters of the given latitude and longitude. 
 
`/circle/<lat>,<long>/<max>` will return all objects within the given max radius at the specified latitude and longitude.  

`/circle/<lat>,<long>/<max>-<min>` 'min' is an optional parameter. Specifying it however will only return objects that are a minimum distance away from the given latitude and longitude. Supplying the min radius (in meters) create a "donut" type query.
#### Examples
Return all tweets within 100 meters of lat: -41.0 and long: 23.0.  
`http://localhost:8080/twitterdata/tweets/within/circle/-41.0,23.0`  

Return all trajectories (polylines) intersecting a circle at lat: 10.5 long: -35.0 with max radius of 50 meters.  
`http://localhost:8080/portodata/trajectories/intersecting/circle/10.5,-35.0/50`

## Square/Rectangle Queries 
A rectangle query takes a latitude, longitude, width and height and returns all location objects within that region.  
`/rect/<lat>,<long>/` will return all objects within a 100 square meter region of the given latitude and longitude. The latitude and longitude are the upper left point in the rectangle.

`/rect/<lat>,<long>/<width>,<height>` will return all objects within the given region at the specified latitude and longitude and width and height (in meters).  
#### Examples

## Polygon Queries
