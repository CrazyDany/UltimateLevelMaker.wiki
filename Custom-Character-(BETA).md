**Creating custom character is still in test and is not stable! If you encounter any problems, please report them!**

### **Custom Sprite Only**
If you just want to change the character's sprite, leaving the behavior logic the same, all you have to do is replace the sprite node in the character's node. To do this:

1. In the project file system, find the `res://assets/players` folder and place your character's SpriteSheet in it.
2. After that, create a new node of your character's ANIMATED SPRITE in `res://nodes/player_sprites`, placing an additional AnimationPlayer node in it, or 
   simply duplicate the sprite node of the original character Ceaser.tscn
3. In the Sprite node, customize all your character's animations and name them to match the original ones (you can always see them in `Ceaser.tscn`), 
   remember to customize the animations in both the Sprite node and its child Animator node. 

If you have done everything correctly, replacing the Sprite's child node in the player's node on the game scene with your own will change the Sprite! Don't forget that when you add a sprite to a player node, it must be named Sprite, otherwise the game code will not consider it correctly!


### **Fully Custom Character (WIP, BETA)**
The character code is still not perfect and can be difficult to modernize, so if you decide to do something like this, get ready for a little difficulty!

To create your own character, you first need to extend the script of the original character. You can create a new script that inherits everything from the original script, or any other way you like

The character script is located in `res://nodes/player.tscn`

All the code is divided into states using functions, which means that in order to change a specific behavior, like jumping or walking, or to create a new one (like dash) you need to add or change a state function.

A state function is a function that handles a specific state of the player and how depending on different events, like input and other states. 

Below is a list of already existing state functions that are implemented in the script:

* get_input - _Receives input from keys or other controls and writes it to variables (see Variables->Input for details)_

* handle_animator - _Handles animations, sets them to match states_

* gravity - _Adds gravity to your character (How unexpected!)_

* horizontal_move - _Allows character to move (walk and run)_

* jump - _Allows the player to jump_

* using_s_meter - _Allows the player to use and accumulate SMeter_

* buffer_jump - _Allows to buffer the jump input_

And of course, to change the code of an existing state function, you simply override it, as if creating it anew

To turn state functions on and off, you just need to add or remove its call in the main function `_physic_procces`

If you want to add your own behavior function, just write it and call it in _physic_procces
For example:

![example code](https://carbon.now.sh/?bg=rgba%2874%2C144%2C226%2C1%29&t=one-dark&wt=none&l=auto&width=680&ds=false&dsyoff=20px&dsblur=68px&wc=true&wa=true&pv=56px&ph=56px&ln=false&fl=1&fm=Fira+Code&fs=14px&lh=152%25&si=false&es=2x&wm=false&code=func%2520_physic_procces%28delta%29%253A%250A%2520%2520handle_dash%28delta%29%250A%2520%2520%252F%252F...%250A%250Afunc%2520handle_dash%28delta%253A%2520float%29%253A%250A%2520%2520if%2520Input.is_action_just_pressed%28%2522Dash%2522%29%253A%250A%2520%2520%2520%2520velocity.x%2520%252B%253D%2520dash_speed*delta%250A%2520%252F%252F...)

_This is just an example of code without variable declaration and much more! Don't think that the code will just add dash if you put it in_

You can always look at the source code of the engine, including the code of the state functions, to use it
