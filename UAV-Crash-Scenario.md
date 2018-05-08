In the UAV Crash Scenario a quadcopter collides with a transformer causing a power outage in the city. It is the users job to repair the transformer and return power to the city.

The UAV Crash Scenario was implemented with new code that requires a set of waypoints to be placed in the Substation Scene. The object to which the script is attached will follow along this set of waypoints. For the UAV, once it reaches its destination (a transformer), an interaction is triggered between the UAV and the transformer which causes the transformer to smoke and spark and cause a power outage. There is also a force applied to any nearby objects, including the user if they are close enough and the UAV. The UAV has a rigidbody attached to it; when it crashes into the transformer the rigidbody switches to “Use Gravity,” causing the force applied from the transformer to affect the UAV’s position, causing it to get blown away by the force and ultimately fall to the ground. 

## Progression

Watch the event unfold ➜ Interact with smoking _Transformer 2_ to repair it ➜ Interact with _Transformer Breaker 2_ switch located inside the back door of the _Control Room_ to return power to the city

## Observations

* Quadcopter does not list as it changes directions or moves.
* Quadcopter's path is too angular.
* Quadcopter is not flying with a face forward.
* Quadcopter's propellers are turned sideways.

## Suggestions

* Make it so the quadcopter can be picked up.
* More detailed interactions.
* Add a trash can to throw quadcopter into.
* Increase quadcopter's movement speed.
* Remove ladder behind transformer 2 for this scenario.
* Remove scraper and test kit from wall for this scenario.

## Known Issues

* Despite the Blender model appearing solid when rendered in Unity it's missing faces.
* Quadcopter's propellers were turned sideways by mistake.
