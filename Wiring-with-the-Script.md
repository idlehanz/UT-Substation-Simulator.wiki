# **Instructions for using the wiring script:**
***
Adding wiring using the wiring script requires the use of Wire Nodes. Wire Nodes are a non-rendered placeholder which illustrate the ends of wiring sections. Wire Nodes can be found on all electrical components and can be duplicated with ease. However, these nodes must be interconnected via the Unity GUI.

The current naming convention has the Wire Nodes lettered corresponding to their position on the left or right chain, numbered according to the device they are attached to, and then numbered according to their position on that device. For example, the second wire node on the first pole on the right side would be Wire Node R1.2. Maintaining this convention will make tracking changes easier for future teams. Under no circumstances should Wire Nodes be left unnamed nor should duplicate names be used, as this makes it nearly impossible to track changes or to implement new wiring schemes as is shown in the steps below. 

## Adding Wires
***
Adding wiring via the wiring script is easy, though not intuitive. After planning out your wiring route and implementing the devices you wish to interconnect, the user should select the node from which a wire will leave. This node will have a setting in the GUI called "Next Node" shown below, next to this setting is a small radio which when clicked will open a selection window:

![picture1](https://github.com/idlehanz/UT-Substation-Simulator/blob/additionOfFilesTest/Picture1.png)

From this window, you can select the destination Wire Node. There will not be a wire placed until the simulation runs, but it will appear. 
These steps should be repeated for each wire that needs to be added. It is considered a best practice that wires should not appear to come from no-where. This means some creativity is required in the placement of ends of nodes. For two examples see either end of the Substation Wiring. The source end of the wiring is appearing from nowhere, however, it is placed in such a way that it cannot be seen by the player during the course of the game. Another possibility, shown at the city end of the substation wiring, shows the wires disappearing into the ground. This can be used to simulate underground wiring, as needed. 

## Known Issues
***
* The wires have been fixed, but there may be a chance as the engine updates or new pushes are made, problems may occur. Occasionally the wire nodes will collide with certain other objects causing the wires to become erratic. This is generally corrected by resetting the wire nodes or fixing any collider additions in the inspector that may arise.