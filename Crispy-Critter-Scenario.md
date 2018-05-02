In the Crispy Critter Scenario a squirrel finds its way onto a high-voltage transformer and causes a power outage in the city. It is the users job to remove the remains of the squirrel, repair the transformer, and return power to the city.

## Progression

Watch the event unfold ➜ Pick up the _Scraper_ hanging on the front outside wall of the _Control Room_ ➜ Climb the _Ladder_ behind _Transformer 2_ ➜ Left-click _Crispy Critter_ to remove its remains from transformer with the _Scraper_ ➜ Interact with smoking _Transformer 2_ to repair it ➜ Interact with _Transformer Breaker 2_ switch located inside the back door of the _Control Room_ to restore power to the city

## Observations

* The squirrel has been set to navigate paths within the substation using way-points. When the squirrel reaches the top of the transformer, it will be pinned to the transformer and the transformer will shut off.
* The squirrel has been created in Blender with animations. Right now, the mesh can walk and climb.
* A basic plastic scraper has been added so that the user can safely remove the squirrel.  
* Squirrel doesn't appear to be grabbing anything when in the process of getting electrocuted.
* Squirrel doesn't appear to be climbing physically on the transformer.
* Gravity is disabled for the scraper.
* There are some wayward sparks as the squirrel gets electrocuted.
* Text notifications aren't very helpful.
* Don't need the ladder if the squirrel hangs off the transformer like it does sometimes.

## Suggestions

* Squirrel needs to be better positioned climbing up on and resting atop the transformer before and after electrocution.
* Make it so the transformer can't be repaired before removing the squirrel.
* Randomize which transformer the squirrel goes to.
* Remove wayward sparks.
* Ladder ascension speed needs to be increased.
* Ladder's top platform needs to be bigger to prevent falling off by mistake.
* Add a despawn for the squirrel sometime after it is removed from the transformer.
* Make the squirrel able to be picked up after it is removed from the transformer.
* Increase squirrel movement speed.
* Remove the ladder.
* Remove oil port from the front left corner of transformer for this scenario.
* Scraper probably shouldn't be mounted on wall.

## Known Issues

* Upon executing the crispy critter scenario some amount of the time the squirrel spawns bugged (signified by broken arms). In this state the squirrel flails upon being electrocuted. Can be fixed by reloading.
* Upon being electrocuted the squirrel's tail bugs.
* Upon being electrocuted the squirrel doesn't char like intended.
* "get the scraper tool" text notification needs to be centered like the rest of them.
* The notification text to remove the squirrel from the transformer with the scraper needs to be changed from "get the scraper tool" to "Left click to remove squirrel" or the like.
* "remove squirrel" text notification needs to be replaced with the instructions "Use scraper to remove squirrel before repairing transformer"  
* Scraper can only be picked up and placed back on the wall where it starts once.
* Squirrel chars not upon electrocution but if you repair the transformer and turn on the power before or after removing it.
* If you repair the transformer and turn back on the transformer before removing the squirrel subsequent interactions with the transformer result in the user being flung away from it.
* If the squirrel comes into contact with an object or mesh, it may send it into a loop. Pushing it around or out of the way should break the loop. On a positive note: it will look more like a real squirrels actions. As they say, it's not a bug, its a feature!