Will Need:

//set interval and eventlisteners and canvas 

  var canvas, canvasContext;

  window.onload = function () {
    canvas = document.getElementById('gameCanvas');
    canvasContext = canvas.getContext('2d');

    document.addEventListener('keydown', keyPressed);
    document.addEventListener('keyup', keyReleased);

    setInterval(mainloop, 1000 / 60);
  }

Username and Difficulty strings: //for user to input userName and their preferred difficulty:

var userName = ''; //username text prompt, player enters their name here
  var userPass = false; //case for false entries in name 
  while (userPass == false) {
    userName = prompt("Please enter your name to begin! Max length 10", "Doodle");
    if (userName != null && userName != '') {
      if (userName.length <= 10) { //text limit at 10, so end screen isn't too big and the name fits in the prompt bar

        userPass = true;
      }
    }

  } // end username string
  // difficulty prompt
  var difficulty = '';
  var difficultyPass = false;
  while (difficultyPass == false) {
    difficulty = prompt("Select your difficulty!: easy, medium, hard", "easy");
    if (difficulty == null) {
      difficulty = '';
    }

    difficulty = difficulty.toLowerCase() //converts user enetered text to lowercase to negate error/variation

    if (difficulty.toLowerCase() == 'easy' || difficulty.toLowerCase() == 'medium' || difficulty.toLowerCase() ==
      'hard') {
      difficultyPass = true; // if statement is compatable with criteria then run as true and game will run
    }

    if (difficulty.toLowerCase = null && difficulty.toLowerCase !=
      '') { //stops inproper values from running (numbers or symbols etc.)
      difficultyPass = false;
    }

  } //end difficulty string




player vars:

var pXpos = 375; 
var pYpos = 575;
var pXspeed = 8;
var pYspeed = 8;

var Player = new Player(pXpos, pYpos, P_SIZE, P_SIZE, 'red', pXspeed, pYspeed, gravity, gravitySpeed); //these are the player class vars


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

Game vars:
var totalPlatform = 7;
var gameRun = true;
var setUp = true;

var score = 0;
var lives = 3;
var deaths = 0;

platforms = []; //array



platform vars: // object which will collide with player

var pSize = 25;
    var pYpos = pSize;
    var pXpos = Math.floor(Math.random() * (canvas.width - pSize));
    var pXspeed = Math.floor(Math.random() * (12 - 3) + 3);
    var pYspeed = Math.floor(Math.random() * (12 - 3) + 3);

var platform = new Platform(pXpos, pYpos, pSize, pSize, 'purple', pXspeed, pYspeed); //platform class vars from platform.js to jumper.html

var platforms = []; //platforms array



var gameRun = true; //for running game and game over

functions: //funcs will need:

function mainloop() {
    if (gameRun) {


      if (setUp) {
        player.x = canvas.width / 2 - P_SIZE;
        pYpos = 0 - P_SIZE;


        for (var i = 0; i < totalPlatforms; i++) {
          makePlatform();
        }
        setUp = false;
      }
      // score++; // score count up
      colorRect(0, 0, canvas.width, canvas.height, 'black'); // canvas proportions
      // colorRect(pXpos, pYpos, P_SIZE, P_SIZE, 'red'); // player proportions
      player.draw(); // player draw
      player.Move(); // player movement

      drawText('Score: ' + score, canvas.width * 0.01, 20, '15px century gothic,', 'red'); //score display
      drawText('Lives: ' + lives, canvas.width * 0.915, 20, '15px century gothic', 'blue'); //lives display


 if (platforms.length > 0) { // for each loop for platform array, keeps platforms spawning and movement/hit funcs running
        platforms.forEach(function (platform, i, array) { //platform strings from platform.js
          platform.draw();
          platform.Move();
          platform.hit();
        });
      } // end if


} else { // gameEnd screen when gameRun = false
      colorRect(0, 0, canvas.width, canvas.height, 'black');
      drawText(' Game over ' + userName + ' your score was ' + score, canvas.width * 0.25, canvas.height / 2,
        '17.5px century gothic', 'red'); 
//end game screen for player death
    }

  } // end of func mainloop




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

will need a move, draw and hit function for collision in platform.js:

draw() { //draws platforms calling platform class vars 
    canvasContext.fillStyle = this.c;
    canvasContext.fillRect(this.x, this.y, this.w, this.h);
  }

move() {
this.y += this.ySpeed; // platforms move down

if (this.y > canvas.height) { //when platform reaches bottom of screen respawns at top
      this.w = 70; //platform width
      this.h = 10; //platform height
      this.x = Math.floor(Math.random() * (canvas.width - this.w)); //randomised platXpos spawn
      // this.xSpeed = Math.floor(Math.random()*(6 - 1) + 1);
      this.ySpeed = Math.floor(Math.random() * (3 - 1) + 2); //randomised platYspeed 

      this.y = 0 - this.h;
    }
}


hit() { //for platform collision of player score will need to tick up during this event 
//collision string will look something like this, will need more ifs for out of bounds 

    if (this.y + this.h > player.y && this.y < player.y + player.h && this.x + this.w > player.x && this.x < player.x + player.w) {
      // spacePressed = true;
      player.y -= player.ySpeed;
      score += 1;

}

In player.js: Will need

class Player { //player class vars for html
  constructor(x, y, w, h, c, xSpeed, ySpeed, yVel, thrust) {
    this.x = x;
    this.y = y;
    this.w = w;
    this.h = h;
    this.c = c;
    this.xSpeed = xSpeed;
    this.ySpeed = ySpeed;
    this.yVel = yVel;
    this.thrust = thrust;
  } //end func

draw function:

draw() { // draws player square by, calls player vars from class into the html function
    canvasContext.fillStyle = this.c;
    canvasContext.fillRect(this.x, this.y, this.w, this.h);
  } //end func

move function for player movement:

Move() { //player gravity and movement 
    // this.x = canvas.width / 2 - this.h;
    this.y += this.yVel; //gravity
    this.thrust = -5;
    this.yVel += 0.10; //bounce height & gravity strength
    // this.thrust += -5; //gravity
    // console.log(this.yVel)

    if (rightPressed) { //move right
      this.x += this.xSpeed;
      if (this.x > canvas.width) { // once out of right screen wrap to left 
        this.x = 0;
      }
    }
    if (leftPressed) { //move left
      this.x -= this.xSpeed;
      if (this.x < 0) { // once out of left side of screen wrap to right
        this.x = canvas.width - this.w;
      }
    }
    if (spacePressed && this.y > 0) { // cant go out of top of screen, jump
      // this.ySpeed = 3;
      this.yVel = this.thrust;
    }
if (this.y > canvas.height) { //player fall loop and death case for lives (this is how the player will die)
      this.y = 0 + this.h;
      this.x = canvas.width / 2 - this.h;
      lives -= 1; // loose lives when fall below screen
      deaths++;

      if (deaths >= 3 && lives <= 0) { // player deaths wil
        gameRun = false;
    } // game end on deaths for easy

