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
-City skyline has been added to the background to make it more apparent when the power goes down.  
-The transformers have been labeled with switches moved inside the station.  
-The station yard has been opened up to allow the user to step outside the gate.   
-An Easter egg has been added outside the confines of the station yard.
  
  
Known bugs:  
-The wires have been fixed, but there may be a chance as the engine updates or new pushes are made, problems may occur. Occasionally the wire nodes will collide with certain other objects causing the wires to become erratic. This is generally corrected by resetting the wire nodes or fixing any collider additions in the inspector that may arise.  
-If the squirrel comes into contact with an object or mesh, it may send it into a loop. Pushing it around or out of the way should break the loop. On a positive note: it will look more like a real squirrels actions. As they say, it's not a bug, its a feature!  
-As mentioned earlier, watch out for updates to the engine. Any change can break the engine with no knowledge from the debugger.  
  
Possibilities for future teams:  
-The Hills have been carved in such a matter to allow for a vehicular scenario to occur. This could be a drunk driver, a runaway truck, etc...  
-The trees could be made bigger and perhaps can have one fall into the yard.  
-The panels could be made to be dynamic so that the switches could be made more realistic.  
-Could make the change from Unity to UE4. UE4 can give grants for the sake of creation. Unity is great for prototyping, but UE4 may prove more useful for implementation.  
-Bounds would need to be to be implemented for outside the yard so the user will not fall into oblivion. 

## Progression

Watch the event unfold ➜ Interact with smoking _Transformer 2_ ➜ Pick up the _Scrapper_ hanging on the front outside wall of the _Control Room_ ➜ Climb the _Ladder_ behind _Transformer 2_ ➜ Left-click _Crispy Critter_ hit box located on top of _Transformer 2_ to remove remains ➜ Interact with _Transformer Breaker 2_ switch located inside the back door of the _Control Room_

## Observations

## Suggestions

## Known Issues
