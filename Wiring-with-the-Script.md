# **Instructions for using the wiring script:**
***
Adding wiring using the wiring script requires the use of Wire Nodes. Wire Nodes are a non-rendered placeholder which illustrate the ends of wiring sections. Wire Nodes can be found on all electrical components and can be duplicated with ease. However, these nodes must be interconnected via the Unity GUI.

The current naming convention has the Wire Nodes lettered corresponding to their position on the left or right chain, numbered according to the device they are attached to, and then numbered according to their position on that device. For example, the second wire node on the first pole on the right side would be Wire Node R1.2. Maintaining this convention will make tracking changes easier for future teams. Under no circumstances should Wire Nodes be left unnamed nor should duplicate names be used, as this makes it nearly impossible to track changes or to implement new wiring schemes as is shown in the steps below. 

## Adding Wires
***
Adding wiring via the wiring script is easy, though not intuitive. After planning out your wiring route and implementing the devices you wish to interconnect, the user should select the node from which a wire will leave. This node will have a setting in the GUI called "" shown below, next to this setting is a small radio which when clicked will open a selection window:
