

### assignAgentSrcNodes():
The propuse of this function is to assign the agents their initial positions at the beggining of the game. The function returns the number of agents which have a pokemon to currently go to. 
If the amount of agents is equals to the pokemon amount, we will put each agent next to each pokemon. If the amount of agents is smaller then pokemon amount, we will pul the agent next to the pokemon with the hihgest value. Else we will set random possition to each agent. In this case, not all agents might have a destination.

### assignNewPokemonToAgent():
The propuse of this function is to choose the best agent to allocate the new pokemon to. Once we get new pokemon, we check which agent has the shortestPath to get this pokemon- using TSP algoritms. The function  returns the ID of the agent which was chosen for the new pokemon

### Travelling Salesman Problem (TSP):
The final algorithm is a variation on the [standard TSP](https://en.wikipedia.org/wiki/Travelling_salesman_problem). The function receives a list of nodes (cities) to visit, and returns the shortest path so that all nodes are visited at least once. After much consideration, a greedy algorithm was used to implement this. For each node visited we check which of the other nodes is closest in distance, and go to it. The action is repeated until there are no nodes to visit. The values returned are the list of cities in the correct order of visitation to minimize the distance travelled, and the distance travelled in total to visit all the nodes.