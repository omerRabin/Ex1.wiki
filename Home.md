Welcome to the Ex1 wiki!
runTimes of methods in my project:
methods of WGraph_DS Class:
getNode-O(1)
hasEdge-O(1)
getEdge-O(1)
addNode-O(1)
connect-O(1)
getV(no parameter)-O(1)
getV(key)-O(1)
removeNode-O(n). We loop all neighbors of the removal node to update the remove=O(n)
removeEdge-O(1)
toString-O(n^2). We loop all nodes in the graph, and each node we loop it's neighbors
equals-O(n^2). We loop all nodes twice(loop inside loop)
getMC-O(1)
edgeSize-O(1)
nodeSize-O(1)
methods of WGraph_Algo Class:
init-O(1)
getGraph-O(1)
copy-O(n). This method call to method that contain loop on all nodes in graph to copy deeply
isConnected-O(n^2)-we loop all nodes and in the worst case run about node that has n-1 neighbors
shortestPathDist-like the runtime of shortestPath method, couse we call to it
shortestPath-O(n^2) similar to isConnected
save-O(1)
load-O(1)






