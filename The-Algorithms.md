Here you will find a deeper explanation about the three algorithms, which the charts are comparing.

**Shortest path:**  
The idea – finding the shortest path between two given nodes in a graph. The algorithm is based on Dijkstra's Shortest Path Algorithm (for more explanation - https://www.youtube.com/watch?v=pSqmAO-m7Lk&t=797s)

We start the algorithm by setting each node in the graph as not visited, in its info field, and giving it an unique index. That index will be used in two arrays:
Distance -  the size of the total sum of nodes in the graph, where each slot will represent a distance. At first, each slot initiated to infinity and the source index to 0 (distance of node to itself is 0).
Prev – in each index you will find the previous node that through it we got to the indexed node.
 between the indexed node to the source node that was given. Additionally, a dictionary will be initialized , and will use as a stack – the key will be the index and value will be the node address in the memory. We add the source node to the dictionary.
The main principle is while there is at least one node in the dictionary, is to pop the smallest index  node and going over all of its neighbors. If the neighbor isn’t visited yet – calculate the distance from the popped node to the neighbor node and compare it to the distance in the at the neighbor’s index in the distance array. If the new distance is smaller – update the distance array in neighbor’s index and add the neighbor. Update in the prev array at neighbor’s index that the popped node is it’s predecessor. We add the neighbor to the dictionary.
At the end we retrieve the distance in the distance array at the given destination node’s index and a list with the nodes’ ids of the shortest path – by going from the prev at destination index and following back until we get to source node.  

Animation :  
![](https://upload.wikimedia.org/wikipedia/commons/5/57/Dijkstra_Animation.gif)
