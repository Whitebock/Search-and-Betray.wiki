# Main Menu

The main menu of this game is the first contact point for the player.
This menu was designed to be easily get edited.

***
Demonstration:
![Image of the Menu](http://img4.imagetitan.com/img4/KdWjKsb5AR8QRhm/13/13_menudemo.png)
***

The MainMenuManagment.cs contains several structs, methods etc. for easy adding functions.
In the inspector you can add f.e.x new tabs to the Menu with drag and drop.

####Adding tabs
To add an menu tab, you need just 2 things [Optional an AudioClip]. 
A button that are reliable for activating the tab. And a panel, who represents the content of your tab (So the tab is a panel).

Please make sure that your Panel has the tag "UITab" for central deactivation purposes.
If you have finished your tab. You have to deactivate the panel-gameobject in the inspector.

Now go to the MainMenu game object and add 1 to the cunt of the All Menu Tabs array.
You can now easy add the button and your panel, and if you like to a sound too. 
Thats it, with a click on the button, the panel should be visible.

#####Add functionality
You are now free to add function for your tab, in the MainMenuManagment.cs or somewhere else.