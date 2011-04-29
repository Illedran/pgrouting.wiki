The basic overview of Time Dependent Shortest Path (TDSP) Algorithm is as follows:

[[http://floatingpoints.files.wordpress.com/2011/04/basicoverview.png]]


**1. The time dependent data will be queried from postgres database.**
//Todo- write details

**2. Using the information, a graph will be generated**
//Todo- write details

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

**4. The result will be returned**
//Todo- write details


[1] B Dean. Shortest Paths in FIFO Time-Dependent Networks : Theory and Algorithms,
http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.94.6765