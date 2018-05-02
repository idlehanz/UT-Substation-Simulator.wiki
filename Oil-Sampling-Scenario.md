In the Oil Sampling scenario it is the users job to collect a sample of oil to be sent off to the lab for analysis.

For the Oil Sample Scenario, a syringe was added to the current suite of tools the user can interact with. The preexisting “Interactable” C# scripts were used to add the oil port to the transformers. The Interactable C# scripts make it easy to add GUI elements when the user mouses over the object, link the object to electrical components, and implement bespoke functions for each interactable object. When the oil port is moused over and the interact button pressed (the E key on the keyboard), the syringe “fills with oil.” This is represented by the shader for the glass part of the syringe changing from colorless to slightly yellow. The “full” syringe can then be returned to the test kit in which it begins the scenario and a GUI element will appear in the top right which states “The oil sample has been sent to the lab.”

## Progression

Pick up the _Syringe_ resting within the _Test Kit_ hanging on the front outside wall of the _Control Room_ ➜ Interact with the _Oil Port_ attached to the front left corner of _Transformer 2_ to take a sample ➜ Interact with the _Test Kit_ hanging on the front outside wall of the _Control Room_ to send that sample off to the lab for analysis

## Observations

* Gravity is disabled for syringe.
* Syringe can only be picked up from the test kit and returned to it once per execution.
* Can't return empty syringe back to test kit. 

## Suggestions

* Remove ladder from behind transformer 2 for this scenario.
* Add more detailed interactions. Perhaps having to place the oil port adapter on the transformer.
* Test kit probably shouldn't be mounted on wall.
* Remove scraper from wall in this scenario.

## Known Issues

* N/A