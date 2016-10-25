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
<script type="text/javascript">
carousel = (function(){
  var box = document.querySelector('.carouselbox');
  var next = box.querySelector('.next');
  var prev = box.querySelector('.prev');
  var items = box.querySelectorAll('.content li');
  var counter = 0;
  var amount = items.length;
  var current = items[0];
  box.classList.add('active');
  function navigate(direction) {
    current.classList.remove('current');
    counter = counter + direction;
    if (direction === -1 && 
        counter < 0) { 
      counter = amount - 1; 
    }
    if (direction === 1 && 
        !items[counter]) { 
      counter = 0;
    }
    current = items[counter];
    current.classList.add('current');
  }
  next.addEventListener('click', function(ev) {
    navigate(1);
  });
  prev.addEventListener('click', function(ev) {
    navigate(-1);
  });
  navigate(0);
})();
</script>
<div class="carouselbox">
  <div class="buttons">
    <button class="prev">
      ◀ <span class="offscreen">Previous</span>
    </button>
    <button class="next">
      <span class="offscreen">Next</span> ▶ 
    </button>
  </div>
  <ol class="content">
    <li>1</li>
    <li>2</li>
    <li>3</li>
    <li>4</li>
  </ol>
</div>