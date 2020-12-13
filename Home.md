## Pokeman Game

The main goal of the project is to create game "pokeman game".

![image](https://user-images.githubusercontent.com/61500507/101995642-249e0080-3cd4-11eb-868a-bdff06d9ca69.png)


The game composed of two players:

> The surface:

On the directed wieghted graph .
The game execute against server that scatter pokemans randomly , and give you specific time when the time will finish the game over and the sum of the value appery in your screen, and the number of moves of all the ageants.

> The pokeman:

The game contain knwon number of pokemans in every time ,for every pokeman have value (e.g. almost that the valeu of the pokeman most high so you prefer to eat him) , after that you eat pokeman the server generate another pokeman and put him randomly on the graph.

The pokeman represent as the yellow players.

> The agent:

The server give yon in every level specific number of agents and you need to eat with them the pokemans, the server will kept the sum of the value of all the pokemans and the numbers that you call to the server.

The agent represent as the red players.

**The Practise is** to minimize the moves calls to the server and maximize the value that you eat in given time , you need to find the adapt algorithm that will execute it at minimum time.

The construction of the project:

> The Graph:

At the first part we create directed weighted graph that all the game execute on him.

> The Game:

The second part divide to two parts:

**Logical Game:**

Conceptually all the game can execute at logical level, you only need to find strategic to eat atmost pokemans at minmum time, so we used dijkstra and etc.

**Game Visualization:**

The game have Graphic interface that you can se all the movements of the agents and pokemans.

