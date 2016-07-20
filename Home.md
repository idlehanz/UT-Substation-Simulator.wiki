Welcome to the EPRI-Substation-Simulator wiki!

This is where you will see notes on building the simulator, see the progression of the project over time, and tips and tricks for working in the Blender and/or Unity environment.

##Download Your Editors##

First, get the latest version of Unity at: [Unity 3d download](http://unity3d.com/get-unity/download)

Next, you will probably want Blender to create or modify 3D objects. [Blender download](https://www.blender.org/download/)

**Tip** Unity has great tools for lighting and materials. Blender is far better for meshes (the forms of 3D objects) but Unity has lots of tutorials and an easy-to-use interface for materials, with effects like transparency and metallics.

##Using GitHub##
####The Very Basics####

If you're new to GitHub, the first thing you should do is download the GitHub Desktop app here: [GitHub Desktop Download] (https://desktop.github.com/) 

Once the app is installed, open it and log in to your GitHub account.  Follow the tutorial if you'd like. Then, go to the [repository homepage.] (https://github.com/idlehanz/EPRI-Substation-Simulator) Click "Clone or Download," and select "Open in Desktop."  The app has created a GitHub folder within your Documents folder; let it clone the repository there for ease of access.  This may take some time.

When it's through, a copy of the entire project should be stored on your computer.  Any edits you make are to this copy, and you'll have to use a pull request to merge your edits to the main repository, known as the master branch.  The app's tutorial explains this somewhat, and an explanation more specific to Unity projects is available later in this Wiki.

The tree at the top of the screen shows a history of forks and merges.  The open circle at the end shows pending changes you've made locally; if there are none, it gives the option of opening the repository in your file explorer, where you can make changes.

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

##Version Information##

* Release 1 - UT class, 2015, Original effort, created substation yard, transformers and control house
* Release 2 - (Emma Batson, EPRI intern) - added "swing set", external distribution pole, and wires (Emma also cleaned up the github resources)
* Release 3 - UT class, 2016, Adding the "squirrel scenario"
