This class represnts an Agent in the game that needs to catch the pokemons.  
Each agent has ID, value and speed, current position, src and destintion. 

![](https://media.giphy.com/media/vsyKKf1t22nmw/giphy.gif)

## Basic Functions

### Get/Set_PreviousNodeTime(): 
Return or Set the time that passed from the start of travel from previous node

### Get/Set_PassedPokPos():
Return or Set the position that the agent changed his speed

### Get/Set_ID
Return or Set the ID of the agent 

### Get/Set_Speed
Return or Set the speed of the agent 

### Get/Set_Value
Return or Set the value of the agent- the total value of the pokemons the agent eat until now

### addToPath():
Set the path the agent needs to move on to get the pokemon as fast as he can

### GetPath():
Returns the path the agent need to move on to get the pokemon as fast as he can

### getPokLst():
Returns the list of pokemons for each agent

###  getPokLstHead():
Returns the list of pokemons for each agent

### quadratic():
Method to calculate the results of a quadratic equation (2 values)

## Complex Algorithms

### addTimeStamps(): 

### distanceFromSrcNode():

### findCurrPosOfAgent():
This function gets agent and returns his current position (Point)