All the Graphic Algorithms samples, except the the *Priority Queue* sample, use the `Graph` structure which has three clases. This structure is founded onto the `graphs.h` file.


[image of Classes UML>]![](https://github.com/jorgemedra/Algorithms/blob/master/docs/imgs/GraphStructure.png)


## The `Graph` class

This class has two `unorder_map`s to handle the `Nodes` and `Edges`. The desicion to use unorder_map was made to provide an access near to *O(1)* to each element and to have an access by key.

This class provides the methods to:

+ `long createNode()` creates node and get its id.
+ `void removeNode(long id)` removes a node by its id.
+ `long countNodes()` and `long countEdges()` provide the total amount of nodes and edges.
+ `bool empty()` check is the graph has nodes.
+ `disableAll()` sets the enable property to false, for each `Node` and `Edge`.
+ `void clear()` clears the graph (remove all nodes and edges).
+ `vector<long> NodeKeys()`and `vector<long> EdgeKeys()` provide a list of *Ids* for nodes or edges.
+ `long connectNodes(long vOut, long vIn, long length, bool directed = false)`  connects two nodes and get the id of the new `Edge` which links them.
+ `Node& operator[](long id)` is the access operator to each `Node` by its key.
+ `Edge& operator()(long id)` is the access operator to each `Edge` by its key.
+ `void updateEdgeLength(long id, long length)` modify the length of an `Edge`. **This method is important because it is not possible to modify each `Node` or `Edge` by its access operator from `Graph`**.

## The `Node` class

This class has two `map's which have the relation of adyacentes nodes, income and outcome and a `bool` property to inform of the node has a logical status of enable or disable. This nodes provide the next methods:

+ `long ID()` provides the *ID* of the `Node`.
+ `void enable(bool bEnb)` sets the logical status of the node, enable (`true+) or disable (`false`).
+ `bool isEnabled()` returns the logical status of the node.
+ `void addAdyacenteNodes(long idAdjV, long idEdge, bool isIncomming=false)` link an adyacente `Node` by an `Edge`. The argument `isIncomming` sets if the adyacente `Node` is register into the outcome (`false`) or income (`true`) `map`. **This method is handled by the 'Graph' class**.
+  `vector<pair<long,long>> getAdyacentNodes(bool fromIncomming = false)` provides a `vector` with the relation of adyacent node that are incoming (`fromIncomming = true`) or that are outcomming (`fromIncomming=false`) and its edge. The relation into the pair is: *<IdAdyacenteNode, IdEdge>*.
+ `long countNodesAdy(bool isIncomming=false)`. Provides the total amount of incomming nodes (`fromIncomming = true`) or outcomming nodes (`fromIncomming = false`).
+ `void removeAdyacentNode(long id)` removes an adyacente `Node` and its `Edge`.

> The class `Graph` has the responsibility to create each `Node` by the method `createNode`.

## The `Edge` class

This class represent an Edge which links two Adyacentes nodes. Its properties are:

+ `long _id` is the id f the `Edge`.
+ `long _length` is the length of the `Edge`.
+ `vector<long> _nodes` is a  vector which has two ids which indicate the begin (`_nodes[0]`) and the end (`_nodes[1]`) of the `Edge`.
+ `bool _enabled` has the logical status of the `Edge`.

Its methods are:

+ `long ID()` provides the *ID* of the `Edge`.
+ `long Length()`
+ `void updateLength(long length)` updates edge's the length.
+ `void enable(bool bEnb)` returns the logical status of the edge.
+ `bool isEnabled()` returns the logical status of the edge.

> The class `Graph` has the responsibility to create each `Edge` by the method `connectNodes`.

# Samples
## Creating and connecting nodes sample

```c++
Graph G;
long idNIni = G.createNode(); 
long idNEnd = G.createNode();

long _EdgeIndex = G.connectNodes(idNIni,idNEnd,edge->getLongitud(),_bDirected);
```

## Access to each Node and Edge of the Graph and remove nodes

This sample show's how to use the operators to access a `Node` or `Edge`:

```c++
AFirstSearch fs;
stringstream steps;

Graph T{widget->Graph()}; //Clone the original Graph to get the Tree

T.disableAll(); //disable all elements (Nodes and Edges) as requirement for BFS.
fs.BFS(0,T,steps); //Perform a Bread First Search

//Enable the Nodes of the Graph that are considered in the Tree, after the BFS
for(long n=0; n< T.countNodes(); n++)
 widget->setItemOpacity(T[n].ID(), GITEM_NODE, T[n].isEnabled());

//Enable the Edges of the Graph that are considered in the Tree, after the BFS
for(long e=0; e < T.countEdges(); e++)
 widget->setItemOpacity(T(e).ID(), GITEM_EDGE, T(e).isEnabled());
```

## Getting IDs and Remove Nodes

The next sample shows how to get all node's keys and how to remove one node, and its edge, from the graph.

```c++
bool AFirstSearch::checkDAG(graphs::Graph &G, queue<long>& topologic , std::stringstream &steps)
{
    vector<long> vrtxs = G.NodeKeys(); //Get the list of Node's id 

    //1.- find a Vertex without incoming nodes.
    for(size_t i=0; i < vrtxs.size(); i++) 
    {
        if(G[vrtxs[i]].countNodesAdy(true) == 0) //Get the total adyacente nodes of the current Node
        {
            topologic.push(vrtxs[i]);
            G.removeNode(vrtxs[i]); //Remove the node from the Graph

            if(G.countNodes() > 0) //Get the total nodes of the Graph
                return checkDAG(G,topologic,steps);
            else
                return true;
        }
    }

    return false;
}
```

