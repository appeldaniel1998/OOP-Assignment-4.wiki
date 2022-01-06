 The propuse of this class is to load all data and the information of the Graph,Pokemons and Agents before the game.
The information was taken from a json file , represnting the Graph,the Pokemons and the Agents.  


## Basic Algorithms

### loadGraph():   
Most of the graphs on which we have worked were taken from a json file, representing the vertices and the edges of the graph. This function loads and saves a graph (receiving a relative path to the json file) into an instance of the class. Examples of json files can be seen in the "data" directory of the repository 
  
 ### loadAllPokemons():
This function loads and saves Pokemons (receiving a relative path to the json file) into an instance of the class.   

 ### appendToAllPokemons():
This function checks if pokemon exists in the list of pokemons, if it doesn't exists we will add it to the list. As the position of the pokemon is
immutable, the comparison is performed on it
 
 ### loadAllAgents():  
This function loads and saves Agents (receiving a relative path to the json file) into an instance of the class.   

 ### addAllTimeStamps():  