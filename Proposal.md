## Sea Raider

### Overview

Sea Raider is arcade shooter inspired by original Sea Raider manufactured by by Midway Manufacturing Co. in 1979.
The object of the game is fire torpedos at ships sailing across the horizon. Torpedos are aimed by viewing thru the periscope and fired using a mouse button. You must lead the ships with your torpedos and this is the skill/challenge of the game. After the torpedo is fired you can watch it streak just under the water surface towards the enemy ship. Player is given 10 topedos per game. In the background you hear sonar beeping and once a ship is hit you see and hear the explosion. If player is able to destroy 10 ships with 10 torpedos, game restarts, but ships counter continues to add up destroyed ships.

### Functionality & MVP  

In Sea Raider, player will be able to:

- [ ] Start the game by pressing START button
- [ ] Adjust periscope by moving mouse or using touchpad
- [ ] Fire Torpedo by pressing left mouse button
- [ ] Hear sounds on collisions and when torpedo is fired
- [ ] Select from a list of 'instruments' that will serve as the bases for sound events.

### Wireframes

This game will consist of a single screen made mostly with canvas, current count of torpedos left and ships destroyed. It also will have Game Over sign that will lit up when the game is over.

Page will have Start button to start the game.

![wireframes](js_wireframes.png)

### Architecture and Technologies

This project will be implemented with the following technologies:

- Vanilla JavaScript for overall structure and game logic,
- `HTML5 Canvas` for DOM manipulation and rendering,
- `Web Audio API` for sound generation, processing and control. 
- Webpack to bundle and serve up the various scripts.

All game code will be placed in single javascript file. 

### Implementation Timeline

**Over the weekend**:
- [x] Create backround image for gameplay.
- [x] Create periscope image and make it to response to mouse movements.

**Day 1**: Create logic to move torpedos

- [x] Make proper animations for moving torpedos in different directions
- [x] Find and attach appropriate sound when torpedo is fired.

**Day 2**: Add ships to gameplay

- [x] Find ship image models on the internet
- [x] make them move on the screen


**Day 3**: Create game logic


- [x] Set rules when game should be over
- [x] Count torpedos and destroyed ships
- [x] Implement collision detections
- [x] Count destroyed ships

**Day 4**: Create initial screen to start the game

- [x] Create initial screen that will display previous game score
- [x] Build out list of instruments
- [x] Have a styled `Canvas`, nice looking controls and title


### Bonus feature

- [ ] Increase ships speed every time round is restarted 
