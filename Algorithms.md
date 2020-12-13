## Graph Agorithms

For to use in the class you need to init the class with specific graph and after that you can operate all the akgorithms on the graph.
The class contain some algorithms:

```
Shortest path Distance
```

The algoritm using at dijkstra algorithm. the algorithm using at priority queue to keep all the places that the algorithm visit them and after that finish to move on all the neighbors he poll the next with minimum weight. After that the algorithm mone on all the graph he retur the minimum distance to reach the destination. 

The run Time of the algorithm is O(V+E).

```
Shortest path
```

The algoritm using at dijkstra algorithm, but we add him hashmap that keep all the composed of <Integer , Node>, the integer represent the bet way to come from to this cuurent node and recursively until that he reach to the dest.

The run Time of the algorithm is O(V+E).

```
Connected
```

The algoritm using at dfs algorithm. for two check if the graph is connected he do twice dfs,  the forst time on original grpah and at the second time he operate the dfs on the invesre graph, after that he finish that he can know if have almost single scc, if have there he return true, else he returen false.


```
Save
```

The function generate Json file from the graph that in the class, the json will contain all the edges in array and after that all the nodes in array.


```
load
```

