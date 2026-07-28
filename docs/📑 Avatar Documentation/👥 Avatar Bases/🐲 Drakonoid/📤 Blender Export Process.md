---
weight: 8
---
Here, we go over the process of customizing and exporting the Drakonoid from Blender.
# Customization Menu
![[Drakonoid_CustomizeMenu.png]]

The options on the right will be included and customizable in-game. The right menu’s inclusion is only there for previewing in Blender. 

>[!Danger] 
>The chest size slider should be left as default when exporting!

Unity expects the default scale of the bones when it imports the
FBX. If the bones are scaled differently, that size will be the new “default”. This means corrective blendshapes will not activate at the right size in the radial menu and might cause clipping!

I strongly suggest leaving the “Outfit” and “Wings” option turned on once you’re done, even if you don’t want it on, as you can turn it off in VRChat, and not exporting this might look weird when you
turn them on in VRC.

---
# Keeping Track of Chosen Options
So you have something you’re happy with. Great! You’re almost done. If you were to export now, the model will be very unoptimized. There’s just a thing or two left to do that will ensure everything will work great.

Before we begin though, keep note of which option you’ve chosen in the hierarchy. You’ll know which one when it’s highlighted like so:

![[Drakonoid_SelectOptions.png]]

For this example, we have Ears02, HairLong02 and Horns02, and Wings. This will be good to note when selecting materials and looking for Blendshape fixes.

>[!note]
>At the time the old guide was written, Unity did not, to my knowledge, import Blendshape values. I have not set up this model with this feature in mind.

---
## Joining the options with the Body mesh

We need to combine all the options you’ve chosen into one “Body” mesh, with the exception of the Outfit, **which must remain its own separate mesh. This is EXTREMELY important.**

Go back to Object mode, make sure nothing is selected by clicking in empty space. Select all the meshes that apply to your model while holding shift (if in the 3D view) or CTRL (if in hierarchy); Ears, Hair, Tail tip, Horns, Whiskers, Plates, Crest, Chest Fluff, Wings. Do NOT select the Outfit or the Armature/Bones. You can undo a selection with CTRL+Z. If you’ve got chest fluff or plates, keep in mind it’ll be easier to select them in the hierarchy than in the viewport because the outfit might be hiding them.

You should have something that looks like this:

![[Drakonoid_SelectBlender.png]]

![[Drakonoid_SelectOptions4.png]]

Then, and ONLY then, add the Body mesh to your selection. 
In Blender, the thing you LAST selected will be the “Active” object, which is to say the other things will merge into it, rather than the Body merging into something else. This is important because we want the mesh to be named “Body”. It also ensures that we preserve the order in which the shape keys are listed. The Body should be a lighter orange than the rest.

![[Drakonoid_SelectOptions2.png]]

With the Body now selected, make sure your mouse is inside the viewport (which is the 3D space) and press CTRL+J. This will join all the options you selected into one “Body” mesh. All your options will merge into either BodyF or BodyM, depending on which one you chose. You’ll end up with something like this:

![[Drakonoid_SelectOptions3.png]]

![[Drakonoid_MergeResult.png]]

Nothing in “options” should be left except the ones you didn’t choose. You should be left with BodyF or BodyM, Outfit, and Armature.

If you want multiple horns, this is where you could use the slider to make another set of horns appear, then merge that set with the body as well. Doing this might not work well with anything else, as the slider’s position deactivates bones that aren’t used, so I would not suggest doing this for having multiple hair styles, for instance.
# Exporting from Blender
You are now ready to export the model! However, you need to export in a certain way in order for unity to interpret the model correctly and to ensure useless bones are not exported.

Select everything currently visible in the scene. Put your mouse in the viewport and press “A” on your keyboard to select everything.

![[Drakonoid_SelectExport.png]]

Once that’s done, go to the top left and click File>Export>FBX.

![[Drakonoid_ExportSettings.png]]

You need to save the FBX somewhere outside of your Unity project for the moment. Name it “TDR_DrakonoidCustom”. If you want to export it directly into the Unity project, make sure to replace “TDR_DrakonoidCustom” in Assets>TDR_Drakonoid>FBX.

## Unmerging the Mesh in Blender
While it's great that we have exported an optimized mesh in Unity, leaving the Blend File in this state is undesirable if you want to export with different options. 

Either quit without saving or undo until before the merging process, and you should be good to go.

>[!success]
>You should be ready to move to [[📑 Avatar Documentation/👥 Avatar Bases/🐲 Drakonoid/🥡 Unity Import Process|🥡 Unity Import Process]], or [[📑 Avatar Documentation/👥 Avatar Bases/🐲 Drakonoid/📗 Substance Painter Projects|📗 Substance Painter Projects]].