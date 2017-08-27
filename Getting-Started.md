* **Index**
  * **[Introduction](#Introduction)**
  * **[Setting up your project](#Setup)**
  * **[The Main class](#MainClass)**
  * **[Settings](#Settings)**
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
Download the latest build of LibZ at: https://github.com/winspeednl/LibZ/releases/latest/<br>
Once you have downloaded it, open eclipse (Or any other IDE | We describe it for eclipse here)<br>
Create an new 'Java Project' And give it a name.<br>
Click 'Next >' and then on 'Libraries > Add External JARs...' and select your downloaded LibZ.jar<br>
<br>
Now you have loaded The Library and you are ready to make your project, Easy isn't it?<br>
Right-Click the folder named 'src' and Click 'New > Package' and give it an name.<br>
After that Right-Click your package and Click 'New > Class' And give it a name (IE. Main)<br>
<br>
Let's create a directory for the textures/sounds.<br>
Right-Click on your project directory and Click 'New > Source Folder' and call it 'res'.<br>
place all your textures and sound files in that folder.<br>
<br>
Once you have that go ahead go to the next section because you're done with the setup :D<br>

***

## <a id="MainClass"></a>The Main class ##
We use in this section 'Main.java' As the main class.<br>
To be able to run your game , you need the function 'main'<br>
`public  static void main(String[] args) { ... }`<br>
Inside there put
`GameCore gc = new GameCore(new Game()); // Where new Game() is your main game class`<br>
Between here you can put your settings, take a look at **[Settings](#Settings)** for more.<br>
`gc.start(); // Start your game`<br>

## <a id="Settings"></a>Settings ##
Some settings are required but most are optional.<br>
If you are using fullscreen use `Settings.fullscreen = true;`<br>
Otherwise use `Settings.width = WIDTH; Settings.height = HEIGHT;`<br>
`Settings.title = "TITLE";` Set the window and mainmenu title.<br>
`Settings.version = "0.1";` Set the game version.<br>
`Settings.width = 800;` Set the window width.<br>
`Settings.height = 600;` Set the window width.<br>
`Settings.fpsLimit = 60;` FPS limit<br>
`Settings.width = 800;` Set the window width.<br>
`Settings.width = 800;` Set the window width.<br>
`Settings.width = 800;` Set the window width.<br>

## <a id="GameClass"></a>The Game class ##
We use in this section 'Game.java' As the game class.<br>
After you created your Game class you will have the default class, we need to change that before we continue.<br>
Begin by extending 'LibZ'<br>
`public class Game extends libZ {`<br>
After that you need three functions: init, update and render.<br>
`public void init(GameCore gc) { ... }`<br>
`public void update(GameCore gc) { ... }`<br>
`public void render(GameCore gc, Render r) { ... }`<br>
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
<br>

***

## <a id="PlayerInput"></a>Player input handling ##
Create a new class called 'Player.java'<br>
In your 'Game' class create a new field `Player player;`<br>
Then in your 'init' put `player = new Player(gc);`<br>

Go back to your 'Player' class and create a constructor with 'GameCore' as variable<br>
`public Player(GameCore gc) { ... }`<br>
At the beginning write `Input input`.<br>
Inside the constructor write `input = gc.getInput();` This will give the keyboard functionality to the player.<br>
<br>
To be able to do stuff with the player the 'Player' class needs to extends 'LibZ_Entity'<br>
`public class Player extends LibZ_Entity {`<br>
After that create two function called: update, render.<br>
`public void update(GameCore gc) { ... }`<br>
`public void render(GameCore gc, Render r) { ... }`<br>
<br>
Go to your 'Game' class again and put in the 'update' function `player.update(gc);`<br>
and in the 'render' function `player.render(gc, r);`<br>
<br>
Now for loading and rendering the player, go to your 'Player' class.<br>
Under `Input input;` create a new field `int[] pixels;'`.<br>
Inside your constructor you need to define some variables called: x, y, w, h<br>
Set the 'w' and 'h' to the size of your sprite.<br>
set the 'x' and 'y' to the position you want to start.<br>
to start in the center use:<br>
`x = gc.getWidth() / 2 - w / 2;`<br>
`y = gc.getHeight() / 2 - h / 2;`<br>
At the end of the constructor place `pixels = new Sprite("/Player.png", 0, 0, w, h).pixels; // /Player.png refers to 'res/Player.png'!`<br>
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
To create a map we use the Level class from LibZ.<br>
Go to your 'Game' class and create a new field `Level level;`<br>
Inside the 'init' function place `level = new Level();`<br>
To render your map place `level.render(gc, r);` at the top of the 'render' function.<br>
<br>
If you play it now you see it is black.<br>
In order to display a map you need to set it.<br>
Inside your 'init' function (Must be under `level = new Level();`) create a new `String[]` called 'mapData'.<br>
This is where your create the actual map.<br>
<br>
Sample map (6x5 tiles):<br>
`String[] mapdata = new String[]{`<br>
`    "1", "1", "1", "1", "1", "1",`<br>
`    "1", "0", "1", "1", "0", "1",`<br>
`    "1", "0", "0", "0", "0", "1",`<br>
`    "1", "0", "1", "1", "0", "1",`<br>
`    "1", "1", "1", "1", "1", "1",`<br>
`};`<br>
<br>
If you have that you need to create the tiles.<br>
Create a new `Tile[]` called mapTiles.<br>
`Tile[] mapTiles = new Tile[<number_of_tiles>];` Replace `<number_of_tiles>` with the amount of tiles you have.<br>
To add a new tile:<br>
`Sprite tileSprite = new Sprite("/tile.png", x, y, w, h);`<br>
`mapTiles[0] = level.createTile(tileSprite, 0, 0, w, h, isSolid?(boolean));`<br>
`mapTiles[1] = level.createTile(anotherSprite, 0, 0, w, h, isSolid?(boolean));`<br>
and so on.<br>
<br>
If you have that you are ready to load you map.<br>
`level.loadMap(mapData, w, h, mapTiles, tileSize);` Replace 'w' and 'h' with the width and height of you 'mapData' (int his case it would be w=6, h=5) and Replace 'stileSize' with the size of you tiles you put in 'mapTiles'.<br>
<br>
If you run it again you should see your map appear.

***

## <a id="Enemies"></a>Enemies ##
Creating an enemy is like a player, the only difference is that it doesn't use input.<br>
Create a new class called 'Enemy.java'<br>
In your 'Game' class create a new field `Enemy enemy1;`<br>
Then in your 'init' put `enemy1 = new Enemy(gc);`<br>
<br>
To be able to do stuff with the enemy the 'Enemy' class needs to extends 'LibZ_Mob'<br>
`public class Enemy extends LibZ_Mob {`<br>
After that create two function called: update, render.<br>
`public void update(GameCore gc) { ... }`<br>
`public void render(GameCore gc, Render r) { ... }`<br>
<br>
Go to your 'Game' class again and put in the 'update' function `enemy1.update(gc);`<br>
and in the 'render' function `enemy1.render(gc, r);`<br>
<br>
Now for loading and rendering the enemy, go to your 'Enemy' class.<br>
Create a new field `int[] pixels;'` at the top.<br>
Inside your constructor you need to define some variables called: x, y, w, h<br>
Set the 'w' and 'h' to the size of your sprite.<br>
set the 'x' and 'y' to the position you want to start.<br>
to start in the center use:<br>
`this.x = gc.getWidth() / 2 - this.w / 2;`<br>
`this.y = gc.getHeight() / 2 - this.h / 2;`<br>
At the end of the constructor place `pixels = new Sprite("/Enemy.png", 0, 0, this.w, this.h).pixels; // /Enemy.png refers to 'res/Enemy.png'!`<br>
<br>
Now for rendering the enemy, go to the 'render' function and place:<br>
`for (int x = 0; x < w; x++)`<br>
`  for (int y = 0; y < h; y++)`<br>
`    r.setPixel(this.x + x, this.y + y, pixels[x + y * w]);`<br>
This will loop over the pixels and render it on the screen.<br>

***

## <a id="Sound"></a>Sound ##
What is a game without sound.<br>
To create a new sound, go to your 'Game' class and create a new field<br>
`public Sound jump = new Sound("/Jump.wav"); // '/Jump.wav' refers to 'res/Jump.wav'`<br>
Now you have an sound, you could play it back using `jump.play();`. Easy as pie, Right?