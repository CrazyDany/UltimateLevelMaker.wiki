**Creating custom character is still in test and is not stable! If you encounter any problems, please report them!**

## Custom sprite only
If you just want to change the character's sprite, leaving the behavior logic the same, all you have to do is replace the sprite node in the character's node. To do this:

1. In the project file system, find the `res://assets/players` folder and place your character's SpriteSheet in it.
2. After that, create a new node of your character's ANIMATED SPRITE in `res://nodes/player_sprites`, placing an additional AnimationPlayer node in it, or 
   simply duplicate the sprite node of the original character Ceaser.tscn
3. In the Sprite node, customize all your character's animations and name them to match the original ones (you can always see them in `Ceaser.tscn`), 
   remember to customize the animations in both the Sprite node and its child Animator node. 

If you have done everything correctly, replacing the Sprite's child node in the player's node on the game scene with your own will change the Sprite! Don't forget that when you add a sprite to a player node, it must be named Sprite, otherwise the game code will not consider it correctly!