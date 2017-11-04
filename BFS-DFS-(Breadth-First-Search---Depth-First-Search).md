## Files
+ frmgraphs.ui
+ ui_frmgraphs.h
+ frmgraphs.h/cpp
+ graphwidget.h/cpp *A widget to draw and handle graphs*
+ gnode.h/cpp  *Has the code to draw a node into the graph widget.*
+ gedge.h/cpp  *Has the code to draw a edge into the graph widget.*
+ tnode.h/cpp *Has the code to represent a Tree Node with its edge.*
+ afirstsearch.h/cpp *Has the algorithms BFS, DFS, validation of Bipartiteness and validation of DAC.*


## Description

This section talks about the tow menus:
+ Breadth First Search (BFS) and Depth First Search (DFS) for undirected graphs.
+ Breadth First Search (BFS) and Depth First Search (DFS) for directed.

![](https://github.com/jorgemedra/Algorithms/blob/master/docs/imgs/GraphMenu.png)

Both of them use the same files and algorithms to performe BFS and DFS (**afirstsearch.h/cpp**), the main difference is that for Undirected graph the algorithm BFS/DFS use the vector `_adjsOut` to store all the nodes that are adjeacentes to the it unlike for Directed Graphs that used a vector `_adjsOut` to store the reference of all nodes that are comed in and the vector `_adjsOut` to indicate all the nodes that are come out.

![](https://github.com/jorgemedra/Algorithms/blob/master/docs/imgs/GraphWindow.png)

### How to use

In any of both case (Directed or Undirected) you mus create nodes and connect each them. These are the instrucctions for create and connect:
 
+ **Create**: Double Click into the canvas space. Onece the canvas space recived the double click a new node, indexed from cero (0), will be created.
+ **Connect**: To connect tow nodes, you must hold press the key *Shift* and make a single click over each of them nodes. If the Graph is directed, the sense of arrow will be the orden in which the nodes has been selected.

Once the Graph has been built, press the button **Build Tree** to execute the algorithm **BFS** or **DFS**. 

+ In the case of undirected graph, BFS add a Bipartiteness property validation. 
+ In the case of directed graph, it's possible to validate the *Directed Acyclic Graph* (**ADG**) propertie, checking over the option *Check DAG Property.*

The result of operation will be showed into the log section.

# The Algorithm

## BFS and Bipartiteness validation

This algorithm use the next structures:

+ `vector<bool> discovey` to check if a node has been discovered. Each index corresponds to node from the graph G.
+ `vector<int> parents` to set the parent to which each node is owned. Each index corresponds to node from the graph G and its value has the Id of the Node Parent for this node. For the root node its value is **-1**.

```

```

## DFS



```

```

## DAG validation



```

```


# References

+ [Algorithm Design,  by Jon Kleinberg](https://www.amazon.com.mx/Algorithm-Design-Jon-Kleinberg/dp/0321295358)