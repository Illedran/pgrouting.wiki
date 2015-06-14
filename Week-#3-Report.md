## My initial plan: 

  *   To understand how boost works.
  *   Fork osm2pgrouting repo.
  *   To work on issues created on osm2pgrouting repo. 
  *   Understanding the osm2pgRouting architecture. 

## What did i do this week?
* I was busy this week with FOSS4G India conference so contribute much to GSOC
* Here is the abstract of the paper presented at the conference : With the increased shift towards GeoSpatial Web Services on both the Web and mobile platforms especially in the user-centric services, there is a need to improve the query response time.
This paper attempt to evaluate the performance of an existing NoSQL database and SQL database with respect to LineIntersection problem across a range of databases.
SQL databases face scalability and agility challenges and fail to take the advantage of the cheap memory and processing power available these days. While NoSQL databases can handle the rise in the data stored and frequency at which it is accessed and processed which are essential features needed in a multiple geospatial data where we do not need a fixed schema(geometry) and fixed data size.
For this comparative study, MongoDB is the NoSQL engine while the PostGIS is the chosen SQL engine. The dataset consisted of two independent layers of horizontal lines and vertical lines with incremental lengths and their size varied from ten lines to ten thousand lines in each layer. All the data in the analysis was processed using In-memory and no secondary memory was used.
Initial results suggest that MongoDB performs better by an average factor of 25x which increases exponentially as the data size increases in both indexed and non-indexed operations. Given these results NoSQL databases may be better stated for simultaneous multiple-user query systems including Web-GIS and mobile-GIS. Further studies are required to understand the full potential of NoSQL databases across various geometries and spatial query types.

## What will I be working on next week? 
* start filling the wiki about [osm tags](http://wiki.openstreetmap.org/wiki/Tags)focusing on the tags osrm uses [here](https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/car.lua)
* Meeting with mentor on monday, tuesday and wednesday
* start to code the program::options
* start filling the wiki about [osm tags](http://wiki.openstreetmap.org/wiki/Tags)focusing on the tags osrm uses [here](https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/car.lua)
* Thursday and Friday work on the wiki


## Did I meet with any stumbling blocks?
* Boost is new to me so I have implementation doubts which I will ask my mentor after full research.