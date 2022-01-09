# **Edge**

This class represents the edges between two vertices (nodes) , source and destinations, in the graph.

**Attributes:**
* src
* dest
* weight
* info
* tag

**Methods:**
* __init__ - constructor
* setSrc - updates the source
* setDest - sets the destination
* setWeight - sets the weight
* setInfo - sets the information
* setTag - sets the tag

# **Node**

This class represents the vertices.

**Attributes:**
* key
* weight
* info
* tag
* pos

**Methods:**
* __init__ - Constructor
* setKey - Sets the vertex key
* setWeight - Sets weight
* setInfo - Sets the vertex information
* setTag - Sets the vertex tag
* setPos - Sets the vertex position

The following methods helps us sort the queue, in order to make comparations between Nodes objects, during the dijkstra algorithm:
* _repr_ 
* _lt_ 
* _le_ 
* _eq_ 
* _ne_ 
* _gt_ 
* _ge_ 

# **DiGraph**

The class represents the graph

**Attributes:**
* nodes
* edges
* SizeOfEdge
* list_nodes
* list_edges
* mc

**Methods:**
* v_size - Returns the number of vertices in this graph
* e_size - Returns the number of edges in this graph
* get_all_v - Return a dictionary of all the nodes in the Graph, each node is represented using a pair
* get_list_nodes - Returns the nodes list
* get_list_edges - Returns the edges list
* all_in_edges_of_node - Return a dictionary of all the nodes connected to (into) node_id, each node is represented using a pair
* all_out_edges_of_node - Return a dictionary of all the nodes connected from node_id ,each node is represented using a pair
* get_mc - Returns the current version of this graph, on every change in the graph state - the MC should be increased
* add_edge - Adds an edge to the graph
             Returns True if the edge was added successfully, False o.w
* add_node - Adds a node to the graph
             Returns True if the node was added successfully, False o.w
* getnode - Returns a node
* remove_node - Removes a node from the graph
                Returns True if the node was removed successfully, False o.w
* remove_edge - Removes an edge from the graph
                Returns True if the edge was removed successfully, False o.w

# **GraphAlgo**

This class represents the algorithms

**Attributes:**
* graph

**Methods:**
* _init_ - Constructor
* get_graph - Returns the directed graph on which the algorithm works on
* load_from_json - Loads a graph from a json file
* save_to_json - Saves the graph in JSON format to a file
* Dijkstra - The algorithm returns the shortest paths from a node to all the other nodes.

For more information:  https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm 
* reset - Resents the graph
* shortest_path - Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm
* shortest_path_dist - 
* TSP - Finds the shortest path that visits all the nodes in the list
* centerPoint - Finds the node that has the shortest distance to it's farthest node
* plot_graph - Plots the graph.
        If the nodes have a position, the nodes will be placed there.
        Otherwise, they will be placed in a random but elegant manner.

# **Button**

This class represents the GUI class for the button object

**Attributes:**
* color (defined as white)
* x
* y
* height
* width
* text

**Methods:**
* __init__ - Constructor
* onTop - When the mouse stands on the button
* draw - Draws buttons on the screen

# **Student_code**

This class represents the GUI game, display the game

**Methods:**
* scale - draws buttons on the screen, relative to min and max screen dimensions
* my_scale - Decorates scale with the correct values
* draw_vertices - Draws the graph's vertices (=nodes) 
* draw_edges - Draws the graph's edges
* draw_agents - Draws the game's agents
* draw_pokemons - Draws the game's pokemons
* check_events - Checks the events type

# **Main**

This class represents the main class in the project

**Methods:**
* ListPokemons - Returns a list of pokemons
* ListAgents - Returns a list of agents
* load_graph - Load the graph from the json file
* load_agents - Load agents to the game from the json file
* load_pokemon - Load pokemons for the game from the json file
* location_pokemon - Returns the pokemon's location by using the linear equation
* shortest_path - Finds the shortest path from one node to another
* shortest_path_dist - Auxiliary method, calculates distance for the shortest_path method
* reset - Resets the nodes
* Dijkstra - Represents the Dijkstra algorithm for finding the shortest paths between nodes in a graph
* threeShortestPath - Returns the shortest path between 3 nodes