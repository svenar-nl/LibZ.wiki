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
<br>
`Settings.title = "TITLE";` Set the window and mainmenu title.<br>
`Settings.version = "0.1";` Set the game version.<br>
`Settings.width = 800;` Set the window width.<br>
`Settings.height = 600;` Set the window width.<br>
`Settings.fpsLimit = 60;` FPS limit<br>
`Settings.splashDisplayTime = 800;` How long does the LibZ logo .<br>
`Settings.fullscreen = false;` Use fullscreen?<br>
`Settings.decorated = true;` Window borders?<br>
`Settings.resizable = true;` Resizable game window?<br>
`Settings.splash = true;` Show LibZ logo before the game starts.<br>
`Settings.menu = true;` Use default menu?<br>
`Settings.closeConfirmation = true;` Show a warning before exiting the game?<br>
`Settings.isRunning = false;` Is the game running?<br>
`Settings.debug = false;` Show debug?<br>
`Settings.libzOverlay = true;` Use the LibZ overlay<br>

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

***

## <a id="Tiled"></a>Tiled map loading ##
To load a map.<br>
`TiledMap tiledMap = new TiledMap("PATH");` PATH on filesystem not inside JAR<br>
Update animated tiles.<br>
`tiledMap.update();`<br>
Render tiles.<br>
`tiledMap.renderBackground(render, Screen);` render: Render class, Screen boolean: false: Render background color the size of the map | true: Render the background color the size of the screen.<br>
`tiledMap.render("LAYERNAME", gc, r);` Render a layer.<br>
Looping over ObjectGroups.<br>
`for (TiledObject objGroup : tiledMap.getObjectGroup("Collision")) {...}`
### TiledObject (ObjectGroup)
`objGroup.name` - String<br>
`objGroup.type` - String<br>
`objGroup.id` - Integer<br>
`objGroup.x` - Float<br>
`objGroup.y` - Float<br>
`objGroup.width` - Float<br>
`objGroup.height` - Float<br>
`objGroup.color` - Color<br>


***

## <a id="Sound"></a>Sound ##
What is a game without sound.<br>
To create a new sound, go to your 'Game' class and create a new field<br>
`public Sound jump = new Sound("/Jump.wav"); // '/Jump.wav' refers to 'res/Jump.wav'`<br>
Now you have an sound, you could play it back using `jump.play();`. Easy as pie, Right?