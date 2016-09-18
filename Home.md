# Install

1. Download the source either via cloning or raw download
2. Open in Unity
3. Build for your selected platform through the Unity build settings

# Scenes

* **StartMenu**: Where players can decide to create a new game or join another player's game
* **CharacterSelect**: Where players notify they are ready to begin and where the host begins the game
* **NetworkMapTest**: The current game map to test players interacting over the network

# Scripts

* **CharacterSelectController**: Handles input on the character select screen
* **CharacterSelectManager**: Handles the logic for confirming that all players are ready and launching into the game
* **FollowPlayer**: Camera script to follow the player
* **GameConstants**: Constants, magic numbers, and hardcoded values go here
* **MotionState**: Decouples the data about an objects motion from its physics behavior. Used so that movement info can be sent over the network without the physics system being active on the other side
* **NetPlayerAnimationController**: Handles updating the animator for players on the network
* **NetworkManager**: Handles connecting to Photon cloud and creating the network session for players to play in
* **SimplePhysics**: Simple raycasted physics scripts
* **SpawnManager**: Handles spawning players into the game
* **StartMenuManager**: Displays the start menu GUI and handles the logic for starting new games and joining existing ones