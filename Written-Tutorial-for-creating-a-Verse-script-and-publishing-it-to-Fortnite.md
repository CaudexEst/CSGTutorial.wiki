This is a tutorial on how to create a Verse file and then upload your island to Fortnite using a simple example script. The example script is making the fan of a turbine spin.

1. Create a new island by using either a blank island or a prefab island

2. From the Content Drawer on the bottom of the screen, look for the Turbine Fan and Turbine Post and drag them onto your island. Make sure the fan blade is pointed in correct position that it rotates along the Y axis.

3. Click on the Verse tab at the top of the screen and open the Verse Explorer. Right-click on the folder with the same name as your island and select "Add new Verse file to project". Name the file "Rotating_Fan" and click Create. This should open a new Verse script in VS code.

4. Write the Verse code
&nbsp;4.1. Add the class SpatialMath by typing **using { /UnrealEngine.com/Temporary/SpatialMath }**
&nbsp;4.2. Add two variables that can be edited from the UEFN details screen by typing **@editable Turbine : creative_prop = creative_prop{}** and **@editable RotationsPerSecond : float = 0.5** in the class of the Verse Script
&nbsp;4.3. In the OnBegin method, replace the Hello World code with the code that will move the fan blade. Start by creating a loop with a simple **loop:** and then storing the current position of the fan blade with **PropTransform := Turbine.GetTransform()**. Next, change the position of the fan blade with the MoveTo method: Turbine.MoveTo(PropTransform.Translation, PropTransform.Rotation.ApplyLocalRotationY(180.0), RotationsPerSecond)**.
&nbsp;4.4. Save the VS code file and return to Unreal Editor for Fortnite. 

![image](https://user-images.githubusercontent.com/73377556/235824800-36c01b62-9d6b-425a-90c2-8954030df7c4.png)

5. Add the script to the island by going to the Content Drawer, clicking on the folder with the same name as the island, clicking on the Creative Devices Folder, and dragging the object with the same name as the script (Rotating_Fan) onto the island. It looks like a small computer terminal.

6. Link the fan blade to the script by finding the **Turbine** variable in the Details section and clicking on "Pick Actor from scene" and then clicking on the fan blade. This should fill the field with the name of the fan blade as it appears in the Outliner.

7. Now that the script is linked, click Launch Session at the top of the screen in order to launch a running game of Fortnite. Scripts are only active in running games.