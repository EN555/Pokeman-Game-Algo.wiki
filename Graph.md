## [Graph](https://github.com/EN555/ex2/blob/master/api/api/DWGraph_DS.java)

The graph is directed weighted graph, it's mean that all the edges are direct and for every 
edge have weight.

For example:

![image](https://user-images.githubusercontent.com/61500507/101994684-d5080680-3ccc-11eb-83d4-8457d5b0299c.png)


The Graph class composed of two classes:

### [Node](https://github.com/EN555/ex2/blob/master/api/api/Node.java)

The node class contains six parameters:
1. key - represent the specific ID of cuurent node.
2. tag - local sighns for specific goals.
3. info - local sighns for specific goals.
4. location - the location of node contains (x,y,z) in the graph.
5. weight - local sighns for specific goals.
6. neighbors - nodes that have edge from the cuurent node to another node.

All the operation on the node need to do from the graph class. 

### [Edge](https://github.com/EN555/ex2/blob/master/api/api/Edge.java)

The edge class contains five parameters:
1. src - the node that the edge start from.
2. dest - the node that the edge connect with her.
3. weight - the weight of th cuurent edge.
4. info - local sign for algorithms.
5. tag - local sign for algorithms.

All the operation on the edge need to do from the graph class. 

### The Graph

The graph composed of two fields:

1. nodes - keep all the nodes of the graph in hashmap.
2. edges - keep all the edges of the graph in hashmap 

In graph class have some important operations:

```
addNode
```

The fuction allow yow to add nodes to the graph, every node with specific ID, they will keep in hashmap according to their key.

```
connect
```

The fuction allow you to connect between two node, you need to put positive weight to the edge and to determine direct for her.

```
removeNode
```

The function allow you to enter node and automatically the function remove all the edges the dependent on her .



