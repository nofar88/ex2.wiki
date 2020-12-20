# EX2
## directed  weighted graph:
### The project was about a weighted directed graph,

#### our class represents a directed graph who is made of nodes and edges every edge has a source node and a destination node, which means this edge creates a path from source to destination (the opposite path may not exist). every edge has a weight filed that represents the "cost" of using this edge during a path, we would like to think about this cost as the time it takes  to get from source node to destination node. that is why non positive weight is not possible.


## DWGraph_DS class:
### main methods:

**getNode**- return the node_data by the node's id- O(1)

**getEdge**- return the data of the edge (src,dest), null if edge does not exist- O(1)

**addNode**- add a new node to the graph with the given node's data.- This is why 2 similar nodes are possible -the ID is unique for each node. Adding a node to the graph more than 1 time is possible since every addition gets a unique id O(1)

**connect**- connect an edge with the given weight between node src to node dest. (if the edge is already exist the new edge update the weight.) O(1)

**getV**- This method return a pointer (shallow copy) for the collection representing all the nodes in the graph. O(1)

**getE(int node_id)**- This method return a pointer (shallow copy) for the collection representing all the edges getting out of the given node (all the edges starting at the given node). O(k) time, k being the collection size.

**removeNode (int key)**- Delete the node (with the given key) from the graph -and removes all edges which starts or ends at this node - O(k), V.degree=k

**removeEdge(int src, int dest)**- delete the edge from the graph (the one from src to dest) O(1)

**nodeSize**- return the number of nodes O(1)

**edgeSize**- return the number of edges O(1)

**getMC**- return the number of changes of the graph O(1)

## DWGraph_Algo class

### main methods:

**init (directed_weighted_graph g)**- Init the graph on which this set of algorithms operates on.

**getGraph()**- Return the underlying graph of which this class works.

**copy**- Compute a deep copy of this weighted graph.

**isConnected**- Checks whether this graph is connected or not. A connected graph means there is a valid path from EVREY node to each other node in this graph, returns true if and only if (iff) the graph is connected. if there is less than 2 nodes returns true).
based on DFS algorithm.

**shortestPathDist(int src, int dest**)-returns the length of the shortest path between src to dest.if no such path --> returns -1.
 based on Dijkstra's algorithm.

**shortestPath(int src, int dest)**-returns the the shortest path between src to dest - as an ordered List of nodes.

**save(String file)**- Saves this weighted (directed) graph.

**load(String file)**-This method load a graph to this graph algorithm.


In the **first part** of the task we had to implement two interfaces: `DWGraph_Algo, DWGraph_DS.`
In the **second part** of the task we were asked to create a system that would allow us to run the Pokemon game.

**Pokemon game instructions**:
The game has Pokemon and agents, the goal of the game is for the agents to try to eat as many Pokemon as possible in as few moves (up to 10 moves per second) until the game time is over.

In order to run the game in the most efficient way (get a high number of points using a low number of moves) we thought of a number of algorithms.

Our thinking was:
Place the agents at the beginning of the game as close as possible to Pokemon with the highest score in order to optimize their run and collect the Pokemon.
To get to the right algorithm we have written a number of functions designed to help us:

## Functions:
**locateAgents**- A function that aims to place agents as close as possible to Pokemon(with the highest score). 
The function that puts the agent number i on the src vertex of the edge where the Pokemon i is located.

**moveAgants**- A function whose purpose is to calculate where each agent should go.
 In this function we used the functions we wrote in the first part of the task. We used the `shortestpath` function, a function that checks the shortest and most efficient route to get from one point to another.
 We used this function to improve the process of going over the graph  efficiently.

**searchPokemon** -  The purpose of the function is to sort the Pokemon according to their distance from the agent.
direct the agent to the Pokemon that is closest to him in terms of distance, and in addition the function tells us with the Pokemon is called "Catch" which means if there is an agent already targeting .
At the end of the function, the  function returns the selected Pokemon.
Sometimes the time between move to move is not enough to accurately capture the Pokemon. So we wrote inside the function that if he tries more than 1 time to catch the Pokemon and fails, then he will continue to another Pokemon in order not to waste precious time.


In the second part of the task we had to create a graphics class that would allow us to see the game. 
We chose to implement this using the JFrame and JPanel display system.
In the `GraphPanel` class we have put all the functions related to graphics such as: drawing the Pokemon, drawing the agents, drawing the edges..
In the `GraphFrame` class we created the view window and added the panel to it.
  In the graphical part of the task we were asked that the graphical window be resizeable and we did this by having each time a move occurs then the graphical window "repaints itself", And we also used the `Range2Range` class that we received along with the task.

### In order to run the game through the jar, you need to enter the ID and the scenario number you want to play in the submission box.
<img width="200" height="150" src="https://github.com/nofar88/ex2/blob/master/doc/%D7%9B%D7%A0%D7%99%D7%A1%D7%94.PNG?">|<img width="200" height="150" src="https://github.com/nofar88/ex2/blob/master/doc/%D7%9B%D7%A0%D7%99%D7%A1%D7%94%202.PNG?"> |
|---|---|






![enter image description here](https://github.com/nofar88/ex2/blob/master/doc/%D7%98%D7%91%D7%9C%D7%94%20%D7%9C%D7%9E%D7%A9%D7%97%D7%A7%201.PNG?raw=true)

![enter image description here](https://github.com/nofar88/ex2/blob/master/doc/%D7%9E%D7%A9%D7%97%D7%A7%20%D7%94%D7%A4%D7%95%D7%A7%D7%9E%D7%95%D7%A0%D7%99%D7%9D.PNG?raw=true)