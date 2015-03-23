List of VRP algorithms with basic information, links, etc. All of these problems are NP-hard and exact solutions are not worth the effort to implement. They are only interesting from an academic point of view. In the real world there are many iterative solutions the give good results in reasonable run-times. Our current TSP solution uses simulated annealing, our single depot with time windows uses a TABU search. If you are interested in working on these I strongly recommend that you read up on TABU search and plan to implement it using a TABU search algorithm. We are open to others solvers but I would be good to discuss that on the dev list and explain the benefits of another algorithm so we can all learn from the discussion.

### Links

* http://wiki4city.ieis.tue.nl/index.php?title=VRP An excellect overview.
* http://wiki4city.ieis.tue.nl/index.php?title=VRPTW
* http://wiki4city.ieis.tue.nl/index.php?title=VRPPD
* http://wiki4city.ieis.tue.nl/index.php?title=VRPSPD

* http://neo.lcc.uma.es/vrp/ Good description of various VRP problems and how to solve them. Also has some benchmark data for testing.
* http://www.verolog.eu/ VeRoLog is the Working Group on Vehicle Routing and Logistics Optimization within EURO, the Association of the European Operational Research Societies.
* https://code.google.com/p/or-tools/ Operations Research Tools developed at Google
* [RinSim](https://github.com/rinde/rinsim/) is a multi-agent system simulator written in Java. It supports problems in the fields of transportation and logistics, most notably pickup-and-delivery problems (PDP).
* [Multi-agent Pickup and Delivery Planning with Transfers](https://www.ri.cmu.edu/publication_view.html?pub_id=7594)
* https://github.com/jsprit/jsprit

### Test Cases

* http://dev.heuristiclab.com/trac/hl/core/wiki/Vehicle%20Routing%20Problem
* http://www.sintef.no/Projectweb/TOP/PDPTW/Li--Lim-benchmark/  (VRPDPTW cases)
* http://neumann.hec.ca/chairedistributique/data/ Various test cases and results.

### TABU Search

One of the key optimiation algorithms used for solving VRP problems is based on the Tabu Search Algorithm. This was developed by Fred Glover and here are some critical papers that you will find referenced in most all VRP papers that use Tabu Search:

* [Tabu Search - Part I](http://leeds-faculty.colorado.edu/glover/TS%20-%20Part%20I-ORSA-aw.pdf)
* [Tabu Search - Part II](http://leeds-faculty.colorado.edu/glover/TS%20-%20Part%20II-ORSA-aw.pdf)
* [Tabu Search: A Tutorial](http://www.cse.unt.edu/~garlick/teaching/4310/assign/TS%20-%20Tutorial.pdf)
* [Fred Glover's Home Page ](http://leeds-faculty.colorado.edu/glover/)

### Papers

Here are a collection of links to papers that I found interesting. There are tons of papers on the web just google for the terms you are interested in:

* [Three Strategies Tabu Search for Vehicle Routing Problem with Time Windows](http://www.hrpub.org/download/20140105/CSIT8-13501666.pdf)
* [Pickup and Delivery with Time Windows : Algorithms and Test Case Generation](http://www.mysmu.edu/faculty/hclau/ICTAI2001.pdf)
* [Overview of VRP Types and Algorithms](http://logvrp.com/staticcontent/html/NetAkil.Logistics.Vrp/en/VRPTypesAndAlgorithms.html)
* [Heuristic algorithms for the vehicle routing problem with simultaneous pick-up and delivery](http://www.crema.unimi.it/Biblioteca/Note_pdf/62.pdf)
* [Large neighborhood search](http://www.diku.dk/~sropke/Papers/lns.pdf)
* [An Adaptive Large Neighborhood Search Heuristic for the Cumulative Capacitated Vehicle Routing Problem](https://www.cirrelt.ca/DocumentsTravail/CIRRELT-2011-02.pdf)
* [An Adaptive Large Neighborhood Search Heuristic for the Pickup and Delivery Problem with Time Windows](http://orbit.dtu.dk/fedora/objects/orbit:8676/datastreams/file_3154899/content)
* [Heuristics for Service Technician Routing and Scheduling Problems](http://othes.univie.ac.at/7906/1/2009-12-18_0300375.pdf)
* [An Adaptive VNS Algorithm for Vehicle Routing Problems with Intermediate Stops](http://www.logistikplanung.tu-darmstadt.de/media/logplanung/schneider_vrpis_tr_1_2014.pdf)
* [Heuristic Techniques for Solving the Vehicle Routing Problem with Time Windows ](http://www.ipcsit.com/vol13/5-ICFIT2011-F010.pdf)
* [A Classification Scheme for Vehicle Routing and Scheduling Problems](http://oai.cwi.nl/oai/asset/6056/6056A.pdf)
* [Towards a model and algorithm management system for vehicle routing and scheduling problems](http://oai.cwi.nl/oai/asset/77/0077A.pdf)
* [A Library of Vehicle Routing Problems](http://www.cs.nott.ac.uk/~exo/docs/publications/library.pdf)
* [A Fast Tabu Search Implementation for Large Asymmetric Traveling Salesman Problems Defined on Sparse Graphs ](http://facultylive.iimcal.ac.in/sites/facultylive.iimcal.ac.in/files/WPS-668.pdf)
* [Tabu Search Implementation on Traveling Salesman Problem and Its Variations: A Literature Survey](http://www.scirp.org/journal/PaperDownload.aspx?paperID=19930)
* [A Tabu Search Heuristic for the Generalized Traveling Salesman Problem](http://www.fsa.ulaval.ca/personnel/renaudj/pdf/Recherche/Congres/ASAC2004/GTSP%20ASAC%202004.pdf)
* [Pickup and Delivery with Time Windows : Algorithms and Test Case Generation](http://www.mysmu.edu/faculty/hclau/ICTAI2001.pdf)
* [Vehicle Routing in Practice](http://www.sintef.no/upload/IKT/9011/Optimering/Hasle_EWGLA2010.pdf)
* [Pickup and Delivery Problem with Time Windows: A Survey](http://www.etapa.net.ec/Documentos%20Varios/Cursos/Pick%20up%20and%20delivery%20problem.pdf)
* [Benchmark Test Cases for VRPTW and PDPTW](http://www.sintef.no/top)
* [Benchmark Test Cases for VRPTW](http://web.cba.neu.edu/~msolomon/problems.htm)
* [Using Column Generation for the Pickup and Delivery Problem with Disturbances](https://www.sintef.no/uploadpages/25890/report.pdf)
* [Models and Algorithms for the Heterogeneous Dial-a-Ride Problem with Driver Related Constraints](https://www.cirrelt.ca/DocumentsTravail/CIRRELT-2010-13.pdf)
* [A Tabu Search Heuristic for the Vehicle Routing Problem](http://www.researchgate.net/publication/227446596_A_Tabu_Search_Heuristic_for_the_Vehicle_Routing_Problem/file/6a85e52e66756ebe17.pdf)
* [A Survey on the Vehicle Routing Problem and Its Variants](http://www.scirp.org/journal/PaperDownload.aspx?PaperID=19355)
* [A general heuristic for vehicle routing problems](http://www.diku.dk/users/sropke/Papers/GeneralVRP_TechRep.pdf)
* [Survey and Overview of VRP](http://disi.unal.edu.co/~gjhernandezp/TOS/ROUTING/VRP1.pdf)
* [Class Note/Lecture on VRP](http://www.discovery.dist.unige.it/didattica/LS/VRP.pdf)
* [Rich Vehicle Routing Problems and Applications, Min Wen, PhD Thesis](http://orbit.dtu.dk/fedora/objects/orbit:83400/datastreams/file_5280227/content)
* [A Two-Stage Hybrid Local Search for the Vehicle Routing Problem with Time Windows](http://cs.brown.edu/research/pubs/pdfs/2004/Bent-2004-TSH.pdf)
* [A CENTROID-BASED HEURISTIC ALGORITHM FOR THE CAPACITATED VEHICLE ROUTING PROBLEM](http://www.cai.sk/ojs/index.php/cai/article/download/192/162)

### TABU search related :
https://class.coursera.org/optimization-002/lecture/57 @12:48

https://class.coursera.org/optimization-002/lecture/59


## TSP - Traveling Salesman Problem

* [...]

## DARP - Dial A Ride Problem
Also see VRPPD below.

* [...]

## VRP - Vehicle Routing Problem

* [...]

## VRPH - Vehicle Routing Problem with Heuristic

* [...]

## CVRP - Capacitated Vehicle Routing Problem

* [...]

## VRPTW - Vehicle Routing Problem with Time Windows

* [...]

## CVRPTW - Capacitated Vehicle Routing Problem with Time Windows

* [...]

## VRPPD - Vehicle Routing Problem, Pickup and Delivery
Also see [VRP Pickup Delivery Problem](VRP Pickup Delivery Problem)
* http://www.dim.uchile.cl/~tcapelle/TESIS/NanryPDPTW.pdf
* http://www.diku.dk/~sropke/Papers/Branch-and-Cut-and-Price%20for%20the%20Pickup%20and%20Delivery%20Problem%20with%20Time%20Windows.pdf
* http://papers.ssrn.com/sol3/papers.cfm?abstract_id=2266430   Check this :[VRP-SDP ](https://github.com/manikanta-kondeti/Reports-/blob/master/10.txt)


