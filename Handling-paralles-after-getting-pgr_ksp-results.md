```
drop table if exists parallel;
CREATE TABLE parallel (
    id serial,
    source integer,
    target integer,
    cost double precision,
    reverse_cost double precision,
    x1 double precision,
    y1 double precision,
    x2 double precision,
    y2 double precision,
    the_geom geometry
);
 INSERT INTO parallel (x1,y1,x2,y2) 
    VALUES (1,0,1,1),(1,1,1,3),(1,1,1,3),(1,1,1,3),(1,3,1,4),  (1,1, -1,1), (-1,1, -1, 3), (-1,3,1,3);
UPDATE parallel SET the_geom = ST_makeline(ST_point(x1,y1),ST_point(x2,y2));
UPDATE parallel SET the_geom = ST_makeline(ARRAY[ST_point(1,1),ST_point(0,2),ST_point(1,3)]) WHERE id = 3;
UPDATE parallel SET the_geom = ST_makeline(ARRAY[ST_point(1,1),ST_point(2,1),ST_point(2,3),ST_point(1,3)]) WHERE id = 4;
UPDATE parallel SET cost = ST_length(the_geom), reverse_cost = ST_length(the_geom);
SELECT pgr_createTopology('parallel',0.001);



select seq, id1 as route, id2 as node, id3 as edge from pgr_ksp('select id, source, target, cost, reverse_cost from parallel', 1, 4, 3);
 seq | route | node | edge 
-----+-------+------+------
   0 |     0 |    1 |    1
   1 |     0 |    2 |    2
   2 |     0 |    3 |    5
   3 |     0 |    4 |   -1
   4 |     1 |    1 |    1
   5 |     1 |    2 |    6
   6 |     1 |    5 |    7
   7 |     1 |    6 |    8
   8 |     1 |    3 |    5
   9 |     1 |    4 |   -1
(10 rows)
 select seq, id1 as route, id2 as node, id3 as edge into parallel_routes from pgr_ksp('select id, source, target, cost, reverse_cost from parallel', 1, 4, 3);
SELECT 10

Alter table parallel_routes add column subroute int;
ALTER TABLE

CREATE AGGREGATE array_accum (anyelement)
(
    sfunc = array_append,
    stype = anyarray,
    initcond = '{}'
);


select distinct seq,route,source,target, array_accum(id) as edges  from (select seq, route, source, target from parallel, parallel_routes where id = edge) as r join parallel using (source,target) 
group by seq,route,source,target order by seq;
 seq | route | source | target |  edges  
-----+-------+--------+--------+---------
   0 |     0 |      1 |      2 | {1}
   1 |     0 |      2 |      3 | {2,3,4}
   2 |     0 |      3 |      4 | {5}
   4 |     1 |      1 |      2 | {1}
   5 |     1 |      2 |      5 | {6}
   6 |     1 |      5 |      6 | {7}
   7 |     1 |      6 |      3 | {8}
   8 |     1 |      3 |      4 | {5}
```