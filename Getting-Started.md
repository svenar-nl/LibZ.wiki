* **Index**
  * **[Introduction](#Introduction)**
  * **[Setting up your project](#Setup)**
  * **[The Game class](#GameClass)**
  * **[Player input handling](#PlayerInput)**
  * **[Creating a map](#CreatingMap)**
  * **[Enemies](#Enemies)**
  * **[Sound](#Sound)**

## <a id="Introduction"></a>Introduction ##
LibZ is an 2D game library written in pure Java.<br>
With LibZ making games becomes easy.<br>
And it's FREE. That means no monthly costs and no royalty fee.<br>


***


## <a id="Setup"></a>Setting up your project ##
Download the latest build of LibZ at: http://winspeednl.co.nf/libz/<br>
Once you have downloaded it, open eclipse (Or any other IDE | We describe it for eclipse here)<br>
Create an new 'Java Project' And give it a name.<br>
Once you have that Right-Click and go to 'Build Path > Configure Build Path' After that select 'Libraries' and Click 'Add External Jar' and select your downloaded LibZ.jar.<br>
<br>
Now you have loaded The Library and you are ready to make your project, Easy isn't it?<br>
Right-Click the folder named 'src' and Click 'New > Package' and give it an name.<br>
After that Right-Click your package and Click 'New > Class' And give it a name (IE. Game or Main)<br>
<br>
Let's create a directory for the textures/sounds.<br>
Right-Click on your game directory and Click 'New > Folder' and call it 'res'. Now Right-Click 'res' and Click 'Build Path > Use As Source Folder'.<br>
place all your textures and sound files in that folder.<br>
<br>
Once you have that go ahead go to the next section because you're done with the setup :D<br>

***

## <a id="GameClass"></a>The Game class ##
We use in this section 'Game.java' As the main class.<br>
After you created your Game class you will have the default class, we need to change that before we continue.<br>
Begin by extending 'LibZ'<br>
`public class Game extends libZ {`<br>
After that you need three functions: init, update and render.<br>
`public void init(GameCore gc) { ... }`<br>
`public void update(GameCore gc, float tc) { ... }`<br>
`public void render(GameCore gc, Render r) { ... }`<br>
To be able to run your game , you need the function 'main'<br>`
public  static void main(String[] args) { ... }`<br>
<br>
once you have that it's time to create the game **yay!**<br>
Add the following to your 'main' function to setup the game window<br>
`GameCore gc = new GameCore(new Game()); // new Game() is this class`<br>
`gc.setname("game name");`<br>
`gc.setWidth(640); // Game width`<br>
`gc.setHeight(360); // Game height`<br>
`gc.setScale(1f); // Game scale`<br>
`gc.setSpriteBGColor(0xFF000000); // Sprite alpha color (Start with 0x then AARRGGBB | 0=black F=white | [0-9 A-F])`<br>
`gc.start(); // Run the game (it first call 'init' then calls update and render)`<br>
``<br>

***

## <a id="PlayerInput"></a>Player input handling ##
Create a new class called 'Player.java'<br>
In your 'Game' class create a new field `Player player;`<br>
Then in your 'init' put `player = new Player(gc);`<br>

Go back to your 'Player' class and create a constructor with 'GameCore' as variable<br>
`public Player(GameCore gc) { ... }`<br>
And write `Input input` at the beginning.<br>
Inside the constructor write `input = gc.getInput();` This will give the keyboard functionality to the player.<br>
<br>
To be able to do stuff with the player the 'Player' class needs to extends 'Entity'<br>
`public class Player extends Entity {`<br>
After that create two function called: update, render.<br>
`public void update(GameCore gc, float tc) { ... }`<br>
`public void render(GameCore gc, Render r) { ... }`<br>
<br>
Go to your 'Game' class again and put in the 'update' function `player.update(gc, tc);`<br>
and in the 'render' function `player.render(gc, r);`<br>
<br>
Now for loading and rendering the player, go to your 'Player' class.<br>
Under `Input input;` create a new field `int[] pixels;'`.<br>
Inside your constructor you nee to define some variables called: x, y, w, h<br>
Set the 'w' and 'h' to the size of your sprite.<br>
set the 'x' and 'y' to the position you want to start.<br>
to start in thee center use:<br>
`x = gc.getWidth() / 2 - w / 2;`<br>
`y = gc.getHeight() / 2 - h / 2;`<br>
At the end of the constructor place `pixels = new Sprite("/Player.png", 0, 0, w, h).pixels; // /Player.png reveres to 'res/Player.png'!`<br>
<br>
Now for rendering the player, go to the 'render' function and place:<br>
`for (int x = 0; x < w; x++)`<br>
`  for (int y = 0; y < h; y++)`<br>
`    r.setPixel(this.x + x, this.y + y, pixels[x + y * w]);`<br>
This will loop over the pixels and render it on the screen.<br>

### Moving your player ###
To move your player, create a new field `int speed = 1; // Player walk speed` and go to the 'update' function.<br>
In this example we use the W,A,S,D keys.<br>
`if (input.isKeyPressed(KeyEvent.VK_W)) if (y > 0) y -= speed;` <br>
`if (input.isKeyPressed(KeyEvent.VK_S)) if (y < gc.getHeight() - h) y += speed;` <br>
`if (input.isKeyPressed(KeyEvent.VK_A)) if (x > 0) x -= speed;`<br>
`if (input.isKeyPressed(KeyEvent.VK_D)) if (x < gc.getWidth() - w) x += speed;`<br>
Once you have that, you're done!.

***

## <a id="CreatingMap"></a>Creating a map ##
W.I.P.

***

## <a id="Enemies"></a>Enemies ##
W.I.P.

***

## <a id="Sound"></a>Sound ##
What is a game without sound.<br>
To create a new sound, go to yout 'Game' class and create a new field<br>
`public Sound jump = new Sound("/Jump.wav"); // /Jump.wav reveres to 'res/Jump.wav'`<br>
Now you have an sound, you could play it back using `jump.play();`. Easy as pie, Right?