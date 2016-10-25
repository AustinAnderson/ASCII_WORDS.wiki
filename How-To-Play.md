Words takes 3 arguments: which player you are (1 or 2), the path for the save file, and the path for the keybinding file<br/>
<br/>
When you first start the program, you will need to create a new game. you do this by adding in the -n flag. only player one can start a new game, so it will always look like <br/>```./Words -n 1 <save> <keys>``` <br/><br/> the keybinding file is optional, but if it is omitted, new bindings cant be saved.

Multiplayer is currently handled by passing an existing save file, restarting the program for each move (client server addition coming soon)<br/>Because of this, continuing a game (or playing the next move) is done with <br/>
```./Words 1 <save> <keys>``` or<br/>
```./Words 2 <save> <keys>```<br/>
depending on which player's turn it is

