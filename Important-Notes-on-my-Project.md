### Basic plan to proceed 

* Generate Initial Solution
  * Reference: [Construction of initial solution ](http://ac.els-cdn.com/S131915781100036X/1-s2.0-S131915781100036X-main.pdf?_tid=9a95386c-f1fe-11e3-8190-00000aacb362&acdnat=1402556336_43b84418f0fbc635f68955067f5fe642) 

  * Based on two algorithms:
      * Sequential Construction
      * Hill Climbing Method. (Also called as Neighborhood Move)

* Optimize the initial solution using TABU.
    * Reference1: [Reactive TABU Search ](http://www.dim.uchile.cl/~tcapelle/TESIS/NanryPDPTW.pdf)
    * Reference2: [Steve's Notes on TABU](https://github.com/pgRouting/pgrouting/wiki/VRP%20Pickup%20Delivery%20Problem)


 * About TABU :
     * [TABU1](http://researchweb.iiit.ac.in/~kondetimanikanta.purushotham/TabuSearch.pdf)
     * [TABU2](http://researchweb.iiit.ac.in/~kondetimanikanta.purushotham/IE789F_tabu)


### Work done till now : 
   * Completed the first part of the problem i.e.., Getting the initial solution.
   * You can find the code here [Code for initial solution](https://github.com/pgRouting/pgrouting/blob/gsoc-vrppdtw/src/vrppdtw/src/pdp.cpp)
   * The header file contains all the data structures required to solve the problem. 

### Work to be done :
   * To complete the second part i.e.. TABU search
   * Integrate into pgRouting.


### Second Part Summary: 
   * Need to store the solutions(Writing a solution class)
   * Need to keep track of moves(SPI, SBR, WRI)
   * TABU is like a memoization technique in Dynamic Programming which helps to keep track of best solutions so far.

### What I learnt :
   * Read different heuristics which are important for NP-hard problems.
   * I was trying to implement everything in Object Oriented Programming. This is the first time I'm coding in oop, I'm learning many things regarding that. Any suggestions are welcome. 
   * Trying to solve some errors using GDB. Steve helped me a lot in understanding it. 
 

### Conclusions:
The experimental results on a large number of benchmark instances indicate that the sequential construction heuristic (SEQ) seems to be the most favourable solution construction method, which can be by easily embedded in a heuristic or a meta-heuristic technique to reach final good quality solutions. With just a few simple lines of code, and without a pre-determined number of vehicles or a solution evaluation mechanism, this algorithm produced good quality results, that are sometimes even better than the results obtained by the most sophisticated parallel algorithm tested in our research (the PBQ algorithm) 

### Practical Applications of VRP-PDP:
    
* Transportation of raw materials from suppliers to factories. 
* Internet-based pickup from sellers and delivery to buyers
* Pickup and delivery of charitable donations from homes to different organizations
* Transport of medical samples from medical offices to laboratories