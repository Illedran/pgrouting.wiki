1. got the data: http://www.geofabrik.de/data/download.html

2. Find out how to install the data into the database (fail is the first 5 or 6 possible links dont look prommising)
  * googling strings:
    * how to instal osm into ubuntu   tutorial found!!
  * reading this tutorial http://www.slideshare.net/MarcHuang1/osm-installation-en, quite long but found stuff
  * my steps
```
      createdb -E UTF8 mexico
      psql mexico
          create extension postgis;
      sudo apt-get install osm2pgsql
      osm2pgsql -help
      osm2pgsql --slim -a -d mexico mexico-latest.osm.pbf
```

I have the osm data now, could view it using qgis, and:
```
 \dS planet_osm_roads

               Table "public.planet_osm_roads"
       Column       |            Type             | Modifiers 
--------------------+-----------------------------+-----------
 osm_id             | bigint                      | 
 oneway             | text                        | 
 way                | geometry(LineString,900913) | 
```
lots of columns!!!!
I see this very interesting
http://wiki.openstreetmap.org/wiki/Way

