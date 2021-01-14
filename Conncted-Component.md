**Conncted Component:**   
The idea – finding the strongly connected components of given node. The algorithm is based on Kosaraju Algorithm (for more explanation -   https://www.youtube.com/watch?v=Rs6DXyWpWrI&t=12s).  
In this algorithm we are using dfs algorithm to find all the available nodes through the given node (for an explanation about dfs - https://www.youtube.com/watch?v=7fujbpJ0LB4&t=188s).  
Example:  
![](https://images4.programmersought.com/874/d5/d5dc87550181f6def30ad246263ae8f2.png)  
Then we are using dfs on the transpose of the graph to all the available nodes through the given node in the reversed graph.  
![](https://images3.programmersought.com/644/d6/d6b4de157805a5dee9a59dd80974c3a4.png)  
The main principle is to find the intersection of the two dfs’s – because if a node is reachable from the opposites ways of the graph – it means the node is part of the same SCC of the given node.  
