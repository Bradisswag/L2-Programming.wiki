Planning: 

List of variables you will need (copy paste from your code but simplify = no numbers written in)

Variables 
	//Game
        var gameRun
        var isThereAUsername
        var leftArrowKeyPressed
        var rightArrowKeyPressed
        var spacebarPressed
        var timer
        var timerSeconds
        var difficulty
        var oneKeyPressed
        var twoKeyPressed
        var threeKeyPressed
        var lives
        var winner
        var loser;
        var startScreen
        var timerRun
        var beatTime

        //Player SpriteSheet Vairables
        var playerSxPos
        var playerSyPos
        const PLAYER_S_WIDTH
        const PLAYER_S_HEIGHT
        var playerDxPos
        var playerDyPos
        var playerDwidth
        var playerDheight

        var playerSpritesheetXY
        var playerImgTotal
        var rowCount = 0;

        //Player Variables
        var playerXpos
        var playerYpos
        var playerWidth
        var playerHeight

        var playerSize
        var playerXspeed
        var playerYspeed

        var LEFT_KEY
        var RIGHT_KEY
        var leftKeyPressed
        var rightKeyPressed
	
Array 
	Jellyfish (old muliple objects for enemy info)

Object 
	Jellyfish
	
	jellyfishHeight,jellyfishWidth,
	jellyXpos,jellyYpos
	,jellyYspeed.jellyXspeed,jellyWidth,jellyHeight,jellyCount,jellyArray
	
Events
	Keyleft // runs keyPressed function 
	Keyright // runs keyPressed function
        1 // Easy mode
        2 // Medium Mode
        3 // Hard mode

Functions 
	Mainloop // runs 60times per second basic runs game
		//if gameRun == true then run all functions inside it
		
		// if gameRun is false then display endgame score and username
	
	playerMove
		// if keypressed == true (eg left_key)
			Then change playerXpos by playerXspeed
		// same applies for right key movement
	
	makeJelly
		// get all enemy variables
		// create enemy object that holds variables
		// push enemy object into enemies array
	
	drawJellys
		//forEach loop through jellys array and draw using colorRect function
	
	jellyMovement
		//forEach loop through jellys array moving changing x and y pos
		// if jelly is out of bottom edge of canvas then teleport back to top and move down the screen again 
		// if touching player then remove a live and teleport to top of canvas
	
	
	function colorRect // color

        function drawSprite // draw sprite

        function drawText // texts

        function drawImg // Img draw

