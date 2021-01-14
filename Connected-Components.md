**Connected Components:**  
Here we go over all the graph’s nodes and marking them. Then we go over again and each time we check if a node has a mark – if so,  
running the connected component on that node. We remove the marks of all the nodes that were found in the SCC, in order to save time and work less hard.  These nodes of the SCC will not be running again.