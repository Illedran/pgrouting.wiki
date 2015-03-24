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

I am analyzing the data I get:
```
select oneway,count(*) from planet_osm_roads group by oneway;
 oneway | count 
--------+-------
        | 28491
 no     |  3231
 1      |     8
 -1     |   874
 yes    | 45272
 no;yes |     1
(6 rows)
explicitly there are more 1 way roads than 2 way roads

select oneway,count(*) from planet_osm_line group by oneway;
 oneway | count  
--------+--------
        | 737887
 no     |  29602
 1      |     15
 -1     |   3291
 yes    |  89727
 no;yes |      2
```
http://wiki.openstreetmap.org/wiki/Key:oneway 
737887 records dont have info about direction in lines

* Also analysing with Qgis:

I can see the street where I live, but has no name.

```
Select count(*) from planet_osm_roads where name is NULL;
 count 
-------
 42781

select count(*) from planet_osm_roads where name is not NULL;
 count 
-------
 35096

select count(*) from planet_osm_line where name is NULL;
 count  
--------
 599804
```

* Thinking on what I need and can do:

  - queries with the name involved its out of the question.
  - If I want to route cars its directed graph, if I want to route pedestrians is undirected.

  - I want to follow the structure of http://docs.pgrouting.org/2.0/en/doc/src/developer/sampledata.html#sampledata because they use that in the majority of the functions, so it is wise thing to follow the structure:
```osm_id  source target cost reverse_cost  way```
the geometry is there but with name way so to avoid doing ```way as the_geom ``` I need to change the name

  - I will use only  planet_osm_line  has 860,524 records
  - to simplify the problem (for issue purposes) Can I ignore the fact that there are railways, waterways, etc. and think of them as roads?. (maybe its on those that the NULL applies, going to check this) decided to get rid of them. 
    2 options:
    * logically delete them with: using ```set cost = -1,   reverse cost = -1``` 
    * physically deleting them, (opting for this)
```
create table deleted as select *  from planet_osm_line
 where ("waterway" is not null or "aerialway"  is not null 
     or "aeroway"  is not null or "railway" is not null
     or "route" is not null or boundary is not null);
delete from  planet_osm_line 
 where ("waterway" is not null or "aerialway"  is not null 
     or "aeroway"  is not null or "railway" is not null
     or "route" is not null or boundary is not null);
```
  source and target columns are going o be filled up by pgRouting so I have to decide what cost, and reverse cost means. Based on the length of the geometry which is a distance, very practical, because in case I want to base the costs on time, an operation cost/speed and give that as cost.
  * Have 4 cases:
    - Tagged as one way: "oneway" = 'yes' or "oneway" = '1'

          ```
          cost = length
          reverse_cost = -1
          ```

    - Tagged as one way with geometry reversed: "oneway" = '-1'

          ```
          cost = -1
          reverse_cost = length
          ```

    - Tagged as two way: "oneway" = 'no' or "oneway" = '1'

          ```
          cost = length
          reverse_cost = length
          ```

    - Not Tagged and contradictory tagging:   "oneway" is null or "oneway" = 'no;yes' , this is a problem,
```
select count(*) from planet_osm_line where ("oneway" is null or  "oneway" = 'no;yes');
 708488

select count(*) from planet_osm_line where not ("oneway" is null or  "oneway" = 'no;yes');
 122533
```
The mayority of the lines are not tagged, so the decision on how I am going to handle cost and reverse_cost I will make it by inspecting the data



  

