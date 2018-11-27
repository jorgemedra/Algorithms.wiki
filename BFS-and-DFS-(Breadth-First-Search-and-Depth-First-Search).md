## Files
+ frmgraphs.ui
+ ui_frmgraphs.h
+ frmgraphs.h/cpp
+ graphwidget.h/cpp *A widget to draw and handle graphs*
+ gnode.h/cpp  *Has the code to draw a node into the graph widget.*
+ gedge.h/cpp  *Has the code to draw a edge into the graph widget.*
+ graphs.h/cpp *Has the basic Graph structure that will be used into the algorithms.*
+ afirstsearch.h/cpp *Has the algorithms BFS, DFS, validation of Bipartiteness and validation of DAC.*


## Description

This section talks about the tow menus:
+ Breadth First Search (BFS) and Depth First Search (DFS) for undirected graphs.
+ Breadth First Search (BFS) and Depth First Search (DFS) for directed.

![](https://github.com/jorgemedra/Algorithms/blob/master/docs/imgs/GraphMenu.png)

Both of them use the same files and algorithms to perform BFS and DFS (**afirstsearch.h/cpp**), the main difference is that for Undirected graph the algorithm BFS/DFS use the vector `_adjsOut` to store all the nodes that are adyacentes to the it unlike for Directed Graphs that used a vector `_adjsIn` to store the reference of all nodes that are comed in and the vector `_adjsOut` to indicate all the nodes that are come out.

![](https://github.com/jorgemedra/Algorithms/blob/master/docs/imgs/GraphWindow.png)

### How to use

In any of both case (Directed or Undirected) you mus create nodes and connect each them. These are the instrucctions for create and connect:
 
+ **Create**: Double Click into the canvas space. Onece the canvas space recived the double click a new node, indexed from cero (0), will be created.
+ **Connect**: To connect tow nodes, you must hold press the key *Shift* and make a single click over each of them nodes. If the Graph is directed, the sense of arrow will be the orden in which the nodes has been selected.
+ Each node can be drop at any place into the canvas.

Once the Graph has been built, press the button **Build Tree** to execute the algorithm **BFS** or **DFS**. 

+ In the case of undirected graph, BFS add a Bipartiteness property validation. 
+ In the case of directed graph, it's possible to validate the *Directed Acyclic Graph* (**ADG**) propertie, checking over the option *Check DAG Property.*

The result of operation will be showed into the log section.

## The `TNode`

The `TNode` is the class which represents each node of a graph **G** or tree **T** and consists of:


```c++
class TNode
{
    int _id;          //Id of the node
    int _parent;      //Id of parent
    std::vector<std::pair<int,int>> _adjsOut;  //A vector id and edge adjacentes that for output
    std::vector<std::pair<int,int>> _adjsIn;   //A vector id and edge adjacentes that for input

public:
    //...
};
```

For each node there are two vectors, `_adjsOut` and `_adjsIn`. They have the **ID** of each node and edge that connect it. Both of them (node and edge) are store by pair **pair<Node_ID,Edge_ID>**. 

In the case of `std::vector<std::pair<int,int>> _adjsOut` and undirected **BFS** , it is used in both ways (input and output).

# The Algorithm

## BFS and Bipartiteness validation

This algorithm use the next structures:

+ `queue<TNode*> levelQueue` This is the main queue that BFS uses in its algorithm. It is used to enqueue all the nodes that are discovered by layer.
+ `vector<bool> discovey` to check if a node has been discovered. Each index corresponds to node from the graph G.
+ `vector<int> parents` to set the parent to which each node is owned. Each index corresponds to node from the graph G and its value has the Id of the Node Parent for this node. For the root node its value is **-1**.
+ `vector<int> layerByNode` . This vector stores the Id of layer to which each node owned to.
+ `vector<bool> isOdd` is used to check the Bipartiteness property. If one node has been register as odd node, in its vector position, it has a `true` value.

``` c++
//Initialize
  levelQueue.push(G[root]); // Store the root node to the queue.
  discovey[root] = true;    //The root node has been discovered.
  parents[root] = -1;       //Root Node has no parent.
  layerByNode[root] = 0;    //The main BFS Queue has the first element, from layer zero (root node).
  isOdd[root] = true;       //The first node is Odd.

  while(!levelQueue.empty()) // O(n)
  {
    //Take out the first item from the levelQueue
    node = levelQueue.front();
 
    //Create and add the discovered node to the resulting tree (T), setting the Id of the node parent
    node' = node;
    T[node] = node'; //Add the node to the tree, in its same index.

    //For each node adjacent that the node has, check the if they are discovered, 
    //and check if the 
    for(int i=0; i < adjNodes; i++) //O(e), where e it's the number of edges which the node has
    {
       //Get the Adjacent Node
       std::pair<int,int> adj = node->getAdjacentOut(i);

       if(adj node hasn't been discovered)
       {
           parents[adj] = node; //link the adj node with the 
           
           levelQueue.push(G[adj]); //Add the nodo at the queue (Adding to one level upper)..
           discovey[adj] = true; 

           layerByNode[adj] = layerByNode[node] + 1; //The new child discovered has a upper level.
           isOdd[adj] = !isOdd[node]; //The child must be the opposite of its parent (Odd or Even).
       }
       else
       {
          //Checking Bipartiteness property
         if(isOdd[adj] == isOdd[node])
         {
            //The Graph G has not meet the Bipartiteness property
         }
       }
  }
```

This algortihm has a runtime execution of **_O(|e| + |n|)_**. 

## DFS



```

```

## DAG validation



```

```


# References

+ [Algorithm Design,  by Jon Kleinberg](https://www.amazon.com.mx/Algorithm-Design-Jon-Kleinberg/dp/0321295358)