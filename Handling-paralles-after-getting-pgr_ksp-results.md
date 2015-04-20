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


select distinct seq,route,source,target, array_accum(id) as edges into
paths
from (select seq, route, source, target from parallel,
parallel_routes where id = edge) as r
join parallel using (source,target)
group by seq,route,source,target order by seq;


ksp_test=# select * from paths;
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


create or replace function multiply( integer, integer )
returns integer as
$$
select $1 * $2;
$$
language sql stable;

drop aggregate prod(integer);
create aggregate prod(integer)
(
sfunc = multiply,
stype = integer,
initcond = 1
);

create or replace function expand_parallel_edge_paths( tab text )
returns table ( seq integer, route integer, source integer, target
integer, edge integer ) as
$body$
declare
nroutes integer;
newroutes integer;
rec record;
seq2 integer := 1;
rnum integer := 0;

begin

-- get the number of distinct routes
execute 'select count(DISTINCT route) from ' || tab into nroutes;

for i in 0..nroutes-1 loop
-- compute the number of new routes this route will expand into
-- this is the product of the lengths of the edges array for each route
execute 'select prod(array_length(edges, 1))-1 from ' ||
quote_ident(tab) || ' where route=' || i into newroutes;

-- now we generate the number of new routes for this route
-- by repeatedly listing the route and swapping out the parallel edges
for j in 0..newroutes loop
-- query the specific route
for rec in execute 'select * from ' || quote_ident(tab) ||' where
route=' || i || ' order by seq' loop
seq := seq2;
route := rnum;
source := rec.source;
target := rec.target;
-- using module arithmetic iterate through the various edge choices
edge := rec.edges[(j % (array_length(rec.edges, 1)))+1];
-- return a new record
return next;
seq2 := seq2 + 1; -- increment the record count
end loop;
seq := seq2;
route := rnum;
source := rec.target;
target := -1;
edge := -1;
return next;
seq2 := seq2 + 1; 
rnum := rnum + 1; -- increment the route count
end loop;
end loop;

end;
$body$
LANGUAGE plpgsql VOLATILE STRICT
COST 100 rows 100;
```