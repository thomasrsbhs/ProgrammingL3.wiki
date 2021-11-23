Will Need:

player vars:

var pXpos = 375; 
var pYpos = 575;
var pXspeed = 8;
var pYspeed = 8;

var Player = new Player(pXpos, pYpos, P_SIZE, P_SIZE, 'red', pXspeed, pYspeed, gravity, gravitySpeed);


constants:

const UP_KEY = 87;
const DOWN_KEY = 83;
const LEFT_KEY = 65;
const RIGHT_KEY = 68;
const SPACE_KEY = 32;
const P_SIZE = 25;
const E_SIZE = 25;

key vars:

var downPressed = false;
var leftPressed = false;
var rightPressed = false;
var spacePressed = false;
platform vars:

var pSize = 25;
    var pYpos = pSize;
    var pXpos = Math.floor(Math.random() * (canvas.width - pSize));
    var pXspeed = Math.floor(Math.random() * (12 - 3) + 3);
    var pYspeed = Math.floor(Math.random() * (12 - 3) + 3);

var platform = new Platform(pXpos, pYpos, pSize, pSize, 'purple', pXspeed, pYspeed);

var platforms = [];



var gameRun = true; //for running game and game over

functions: //funcs will need:

func mainloop() //runs all functions through an infinite loop,
 if (setUp) { //makes the run conditions for blocks to spawn for the player, if less than 4 blocks keep making them
     for (var i = 0, i < 4; i++;) {
       createBlock();
}
setUp = false;
}

//will need  platforms.forEach if statement 

func makePlatform() //makes blocks for the player to jump on, use math.floor/math.random to make spawn pos and speed random


func keyPressed() //for reading a key pressed

func keyReleased() //for reading a key released

func colorRect(x, y, w, h, c) //for drawing player and block squares and the canvas


in jumper.js: 

class Player { //for player info, x,y,w,h,size etc.
}

playerMove() //for player movement, gravity and collision
//use if statements for when each direction is pressed

platformMove() //for block move, and collision
//block reaches end of canvas then loops back or disappears

//will need to stop player gravity, and stop player falling while on the block, player will be carried in whatever direction the platform is moving in.


in platform.js:

class Platform {
    constructor(x, y, w, h, c, xSpeed, ySpeed) {
        this.x = x;
        this.y = y;
        this.w = w;
        this.h = h;
        this.c = c;
        this.xSpeed = xSpeed;
        this.ySpeed = ySpeed;
        
    }


