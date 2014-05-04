pgRouting [Gist](https://gist.github.com/) code examples - list your pgRouting function(s), and share, discuss and improve them with others.

## pl/pgsql

* [Add your Gist](https://gist.github.com)

* [TSP and ATSP functions, by Dave Potts](https://gist.github.com/dapotts/6133259). These functions provide some tools for solving Asymmetric TSP problems, utilities for building and check distance matrices.

* [pgr_analyzegraph, modifications by cvvergara](https://gist.github.com/cvvergara/6246202) Modified pgr_analizepraph for handling schemas, also pgr_isColumnInTable and pgr_isColumnInTable were modified to handle schemas.

* [TSP based on Dijkstra](http://hardwarefetish.com/513-pgrouting-dijksta-travelling-salesman-problem-tsp-with-openstreetmap). This is an interesting post with example code I found on the web.

* [pgr_graphviz.sql](https://gist.github.com/woodbri/6401471) is a function that will read an edge table and generate output suitable as input to graphviz that can generate graphical plots of your graph.

## Friends of pgRouting

This section list links to other sites that provide tools that work with pgRouting or provide enhancements to pgRouting that others have developed and are not part of the core product.

* [OSRM-Tools](https://github.com/woodbri/osrm-tools) is a set of tools that allow you to connect pgRouting with the OSM routing engine. OSRM is a high performance routing engine that focuses on speed over configurability. OSRM-Tools provides tools to migrate data from pgRouting to OSRM (this tool is a little dated because OSRM does not supply a stable or documented API for this) and wrapper functions to access an OSRM route server from postgresql.

* [networkReach](https://github.com/GregersP/networkReach) is a function using the core pgr_drivingDistance() function that will return all edges within a cost distance, along with partial edges where the cost goes beyond a node but not all the way to the next node.

