This section will provide better detail regarding any changes made during the creation of the Crispy Critter scenario.   

The Crispy Critter scenario revolves around a squirrel that traverses the substation and knocks out power to a transformer. 
The following statements are a basic overview of what was added and changed since the creation of this scenario:   
-The overall movement has been changed from physics impulses.  
-The wires have been reconfigured to be dynamic, allowing them to be moved around by another object and reactionary to other physical forces.   
-The ground and the sky have been re-textured for both immersion and to prepare the stage for the lightning bolt scenario coming up.   
-A lever was added to be able to activate the first scenario.   
-The squirrel has been created in Blender with animations. Right now, the mesh can walk and climb.   
-The squirrel has been set to navigate paths within the substation using way-points. When the squirrel reaches the top of the transformer, it will be pinned to the transformer and the transformer will shut off.   
-A red/green light has been added to the interior of the substation to simulate when it is safe to work on equipment. This light will display red while everything is in working order and will turn green when the transformer goes down.   
-Hills have been added to give more of a background rather than being in a blank space.   
-A basic plastic scrapper has been added so that the user can safely remove the squirrel.   
-A debugging wand has been added to aid in the development and testing for any tool already within the engine or any that might be developed later.   
-The flood lights have been rigged so that when a transformer goes down, not only does the substation light change, but the flood lights go down as well.   
-A menu with basic functions have been added to increase the range of machines that can run the simulator. This includes resolution, frame rate, vertical sync, inversion of the mouse, field of view, a reload scene button, resume button, and quit button.     
-Multiple lines of code were removed due to being obsolete. As the engine continues the update, it may not always show up in the debugger, but still break the program.   



