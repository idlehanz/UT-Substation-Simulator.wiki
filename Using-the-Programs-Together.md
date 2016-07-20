##Using GitHub with Unity##

####Opening Your Project####

To view or edit the substation project, you must first open Unity. Select the icon towards the upper right corner that says "Open."  Find the EPRI-Substation-Simulator file (cloned according to the instructions above), then Simulation of Power Substation, then Power Substation Simulator (sorry, working on getting rid of extraneous folders but encountered some glitches) and finally choose "Select Folder" toward the bottom right.

Unity will open the project.  If nothing appears in the middle of the screen, go to File---Open Scene---_Scenes---Substation---Open.  Make any edits necessary and save the scene and the project.  Please keep the file tree neat by placing assets into appropriate folders, especially when importing prefabs or materials.

####Merging Your Project####

Once you've made all your edits and saved them, you're ready to merge.

First check your project settings.  Unity should have kept the original project settings, but since Unity's default settings won't upload to GitHub, it's important to make sure they're right.  Go to Edit---Project Settings---Editor and the rightmost window should display the relevant settings.

Make sure that under **Version Control**, Mode is set to **Visible Meta Files**, and that under **Asset Serialization** Mode is set to **Force Text**.  This should allow for a smooth merge. 

##Using Blender with Unity##

When you create an object in Blender, do not save it for import as a blend file. It gets kind of buggy when Unity attempts to render it. Export it as an fbx file into the Prefabs folder within the Unity project files.

Also note that Unity has fairly advanced lighting and materials tools.  Though Blender has similar capabilities, you may find Unity's tools more user-friendly and better-documented.  Blender is far better for creating meshes, but unless you're already familiar with Blender, keep Unity in mind when creating materials. 

