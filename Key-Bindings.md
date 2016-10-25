# Key Bindings
Pressing the bindings key (default is b) allows you to remap keys
![bindings1](https://github.com/AustinAnderson/ASCII_WORDS/blob/master/WikiStuff/KeyBindings/bindings1.png)  

Navigate to the key you want to change with the current mappings for direction keys
![bindings2](https://github.com/AustinAnderson/ASCII_WORDS/blob/master/WikiStuff/KeyBindings/bindings2.png)

Press the current confirm key to start mapping the highlighted key<br/>
The prompt at the top will change to confirm you are changing the key you want
![bindings3](https://github.com/AustinAnderson/ASCII_WORDS/blob/master/WikiStuff/KeyBindings/bindings3.png) 

The system wont let you map two actions to the same key
![bindingsError](https://github.com/AustinAnderson/ASCII_WORDS/blob/master/WikiStuff/KeyBindings/bindings4.png) 

In this example, left has been mapped to the left arrow key<br/>
The change is immediate, and that key will be used for that action unless it is remapped
![bindings4](https://github.com/AustinAnderson/ASCII_WORDS/blob/master/WikiStuff/KeyBindings/bindings5.png) 

Pressing submit will write the current binding to the keybinding file specified when you started the program
<br/>Pressing back will return you to the game

<div class="carouselbox">
  <div class="buttons">
    <button class="prev">
      ◀ <span class="offscreen">Previous</span>
    </button>
    <button class="next" onclick="document.getElementById('1').hidden=true;">
      <span class="offscreen">Next</span> ▶ 
    </button>
  </div>
  <ol class="content">
    <li id="1">1</li>
    <li>2</li>
    <li>3</li>
    <li>4</li>
  </ol>
</div>