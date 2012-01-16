Maximum flow problem is:

Given a graph where edges have some capacities and a set of source and sink nodes, what is the maximum flow that can be sent through sources to sinks provided the following flow constraints are not violated:

* Flow in any is not greater than capacity of edge.
* Sum of flows going out of a node is equal to sum of flows coming into node (except source and sink)

More details can be found on the [wikipedia page.](http://en.wikipedia.org/wiki/Maximum_flow_problem)


***
We use the [push-relabel algorithm](http://www.boost.org/doc/libs/1_46_1/libs/graph/doc/push_relabel_max_flow.html) of the Boost Graph Library at the core.


**SQL flow_result type:**
This will be the result that will be returned by the query.

> CREATE TYPE flow_result AS (src_vertex_id integer, dest_vertex_id integer, flow float8);

**Function prototype for Max Flow with single source / sink:**

> CREATE OR REPLACE FUNCTION pgr_max_flow
> (
>         sql text,
>         sourceList text,
>         sinkList text,
>         directed boolean
> )
> RETURNS SETOF flow_result
> AS '$libdir/librouting'
> LANGUAGE 'C' IMMUTABLE STRICT;

**Example Query**
> Select * from pgr_max_flow
>     (
>     "Select source, target, capacity from pipes",
>          "select 108 as source",  \\Source
>          "select 516 as source",   \\Sink
>          false
>     );