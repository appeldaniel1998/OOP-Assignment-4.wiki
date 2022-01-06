

### assignAgentSrcNodes():

### assignNewPokemonToAgent():

### Travelling Salesman Problem (TSP):
The final algorithm is a variation on the [standard TSP](https://en.wikipedia.org/wiki/Travelling_salesman_problem). The function receives a list of nodes (cities) to visit, and returns the shortest path so that all nodes are visited at least once. After much consideration, a greedy algorithm was used to implement this. For each node visited we check which of the other nodes is closest in distance, and go to it. The action is repeated until there are no nodes to visit. The values returned are the list of cities in the correct order of visitation to minimize the distance travelled, and the distance travelled in total to visit all the nodes.