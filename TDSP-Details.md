The basic overview of Time Dependent Shortest Path (TDSP) Algorithm is as follows:

[[http://floatingpoints.files.wordpress.com/2011/04/basicoverview.png]]


**1. The time dependent data will be queried from postgres database.**


We assume we have following database tables:

   1. Ways: (On lines of the one in pgrouting-workshop)

    * gid
    * source
    * target
    * name
    * the_geom
    * static_length    (In case time dependent routing is not used)
    * any other attributes..

    2.  TimeDepCosts

    * gid
    * day_of_week
    * time_of_day
    * travel_time / arrival_time

    3. TurnRestrictions (Time dependent)

    * node/source

    * time_from
    * time_to
    * node_to
    * ancestors

If only static shortest path query is made, then only table 1 is required.
If time-dependent shortest path query is made, table 1 and 2 will be used.
If in time-dependent shortest path query with turn restrictions is made , all 3 tables will be used.

**SQL Structures and Queries**

//Same as normal dijkstra - Return type
CREATE TYPE path_result AS (vertex_id integer, edge_id integer, cost float8); 


-----------------------------------------------------------------------
-- Core function for time dependent shortest_path computation
-- See README for description
-----------------------------------------------------------------------
CREATE OR REPLACE FUNCTION time_dependent_shortest_path(sql text, source_id integer,
        target_id integer, directed boolean, has_reverse_cost boolean, day_of_week integer, time_of_day double precision)
        RETURNS SETOF path_result
        AS '$libdir/librouting'
        LANGUAGE 'C' IMMUTABLE STRICT;


//TODO: Decide what wrapper functions will be required, including bounding box and sliding window functionality.

**2. Using the information, a graph will be generated**
Code Design

Additional DS to be used besides normal dijkstra:
    typedef struct Time_Dependent_Costs
     {
          int edgeId,
          int day_of_week
          double time_of_day
          double travel_time
     } time_dep_cost_t;


Time_dependent_dijkstra.c

Will contain the main PG_FUNCTION like: time_dependent_shortest_path.
This will call compute_time_dependent_shortest_path. The compute shortest path function can be defined as follows: static int compute_shortest_time_dependent_path(char* sql, int start_vertex,
                                 int end_vertex, bool directed, 
                                bool has_reverse_cost,
                                 path_element_t **path, int *path_count, int day_of_week, double time_of_day)
It will first query ways table as per sql passed, and populate edge_t with the edges.
Then it will query the TimeDepCosts table and generate the time_dep_costs_t
Next it will call the boost_time_dep_dijkstra() from time_dep_boost_wraper.cpp.

time_dep_boost_wrapper.cpp

Main function:
int boost_time_dep_dijkstra(edge_t *edges, unsigned int edge_count, time_dep_cost_t *edges, unsigned int time_dep_cost_count,
int start_vertex, int end_vertex,
bool directed, bool has_reverse_cost,
path_element_t **path, int *path_count, char **err_msg);

It  will generate the boost graph using the information in edge_t.
It will generate the WeightMap using information in time_dep_cost_t.

WeightMap:
It is a type of Boost::PropertyMap.
The key will be Boost::Tuple<unsigned int,int,double>  - representing <edgeId,day_of_week,time_of_day>
The value will be cost (double)

Then it will call the dijkstra_time_dep_shortest_path() defined in time_dep_dijkstra_shortest_path.hpp
This will be the core algorithm.


**3. The core time dependent dijkstra algorithm will be run on the graph**

The core algorithm is referred from [1].

The input to a time-dependent shortest path problem is a directed network G = (N,A) and an arrival time function aij(t) for every arc  (i, j) ∈ A. The quantity aij(t) gives the time of arrival at j if one departs from i at time t. It is assumed that aij(t) ≥ t.
The function aij(t)−t gives the travel time along arc (i, j) if one departs at time t.

If aij(t) is non-decreasing for all (i, j) ∈ A, we say that G is a FIFO network, since in this case commodities will travel through arcs in a First-In-First-Out manner. If this is not the case the problem will be NP Complete. We will therefore assume that G is a FIFO network.

Let P(s, d) denote the set of paths between a source node s and a destination node d. The function EAsd(t) = min{ap(t) : p ∈P(s, d)} gives the earliest arrival time at node d if one leaves s at time t

The pseudo-code for solving the Single source – destination query is as follows:

**Initialization:**

For all i ∈ N\{s} : EAsi(t)←∞

EAss(t)←t

S ←N

**Main Loop:**

While S != ∅

Select i ∈ S minimizing EAsi(t) S ←S\{i}

For all j such that (i, j) ∈ A

EAsj(t) ← min{EAsj(t), aij(EAsi(t))}

**weightMap Abstraction**

I think the design would be more modular if we keep the weightMap independent of the underlying time conventions. Since as Daniel pointed out, this algorithm can also be used for non-road networks.

So, whatever the underlying time conventions, we can assume that in the end the query should return pairs like:

< <edgeId, offset_time> , travel_time/speed >

We will assume that query_start_time is 0, i.e we offset every thing by query_start_time.
The offset_time will be as follows:

As in above example,
If start_tme is 02:00 and day_of_week is -1, and delta as 10 hours.

Then, edge entries for edgeId 1 will be:
< <1, 05:00 > , 30 mph>
< <1, 08:01 > , 55 mph>
< <1, 14:31 > , 30 mph>

Basically, the offset_time will abstract out any internal details of weekdays, change of days etc and it will just contain the offset from start_time.

This will greatly simplify the core time dependent dijkstra implementation.


**4. The result will be returned**
//Todo- write details


[1] B Dean. Shortest Paths in FIFO Time-Dependent Networks : Theory and Algorithms,
http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.94.6765