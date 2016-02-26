# PARIS

## code & requirements
###the code
https://gist.github.com/Remi-C/85b32364a1e8b33af006
### depends on python functions in rc_lib:
rc_lib: https://github.com/Remi-C/PPPP_utilities

## Not the 7 bridges problem

I achieved quit an advanced graph processing method using combination of pgpointcloud, postgis, pgrouting, networkx, scikit learn, postgis topology.

I put it here as example so other people using pgrouting may know that is can be used for advanced stuff, all within the database.

SO first I create a simplified network based on a lot of data from pgpointcloud. I do this using postgis functions. In blue is the network, in grey Paris building, for easier understanding.

![](https://cloud.githubusercontent.com/assets/4725794/11838465/82df7c18-a3e7-11e5-908e-15349c0be495.png)

The goal is to reduce this network so it boils down to only a simple road network. For this I compute the topological distance from any node to any other node below a geometrical distance using postgis to create the node pairs, and the cool pgr_dijkstraCost function. In the image we plot a segment for each node-node pair, and color it according to pgrouting topological distance (notice top right edges are red, because topological distance is big)

![](https://cloud.githubusercontent.com/assets/4725794/11838643/9f473e30-a3e8-11e5-85ec-755aa9ec9328.png)

Then we use plpython , with networkx to create a graph from those segments, then we convert this graph into a distance matrix, then the distance matrix is converted to an affinity matrix, then we use spectral clustering on this matrix !
To make it short, we automatically regroup the nodes of the original network into bigger groups containing nodes topologically close to each other.

![](https://cloud.githubusercontent.com/assets/4725794/11838675/d80f036a-a3e8-11e5-8297-081d7ecb1be0.png)

Then we rebuild a network using postgis topology

![](https://cloud.githubusercontent.com/assets/4725794/11838679/e78eaf0c-a3e8-11e5-9ee3-1c9e2df2e770.png)

then we simplify again this network.

![](https://cloud.githubusercontent.com/assets/4725794/11838690/f86f5b00-a3e8-11e5-87b2-a16ab5b2f1d5.png)

Voila, we go from several thousands nodes and edges to a few dozen, while retaining the original graph layout.

here is the straight skeleton code : https://gist.github.com/Remi-C/8e4f250df3175cae7db6
here are straight skeleton results:
the filtering process is fairly sophisticated.

failure is due to an error of polygon simplification in my end straight_skeleton_failure


![](https://cloud.githubusercontent.com/assets/4725794/13348203/625b6ed4-dc72-11e5-90be-25abd0dae1ed.png)

Results are quite good for such a simple (pure geometry) method

![](https://cloud.githubusercontent.com/assets/4725794/13348213/72ec94ee-dc72-11e5-9586-aa573410650e.png)




