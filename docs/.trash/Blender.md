# Getting Blender

>[!example] Blender Versions:
>The project was made with Blender version **4.0.2 (V1)** or **4.3.0 (V2)**, but the latest version should work just fine. 
>If any major issue occurs, try using:
>- [Blender 4.0.2](https://download.blender.org/release/Blender4.0/) for V1
>- [Blender 4.3.0](https://download.blender.org/release/Blender4.3/) for V2.

Blender can be downloaded from the [blender.org website, here](https://www.blender.org/download/)
![[Pasted image 20260310143022.png]]
# Customizing in Blender

Once you open the blend file, it should look something like this. If you only see a cube, you should update Blender or use version 4.0.2 for V1 and 4.3.0 for V2.

![[Proto_Blender_Viewport.png]]

You can navigate Blender using the middle mouse button to rotate, hold shift and middle mouse to pan, and scroll wheel (or CTRL and middle mouse button) to zoom. Note that V1 and V2’s menus are different, but the process should be similar.

![[Proto_Blender_Menu_Objectmode.png]]

You should notice this customization menu. If this menu is not visible for you, you might need to select the armature and enable “shapes” in the viewport display section of the armature.

![[Proto_Blender_Menu_ShapesToggle.png]]

This customization menu works similarly to Unity animator layers. Currently, the menu cannot be accessed, because we are in Object Mode. To begin customizing, click the customize menu until it is highlighted, and use the dropdown menu in the top left that reads “Object Mode” and set it to “Pose mode”

![[Blender_PoseMode.png]]

In this mode, individual bones can be posed, which is what this menu is controlled with. You can also quickly switch between Object Mode and Pose mode using Ctrl+TAB on your keyboard.

![[Proto_Blender_Menu_PoseMode.png]]
![[Proto_Blender_Menu_PoseMode_V2.png]]

Once in pose mode, the menu should be purple. The knobs can be selected using left-click.

![[Proto_Blender_MoveKnob.png]]

To move a knob, you can click the move tool on the left and drag the red arrow, or press G with your mouse located in the viewport to move them. When using the G shortcut to move, press left click to confirm or right click to cancel.

![[Proto_Blender_MoveKnob_Hair.png]]

You should be able to customize your Protonoid to your liking this way. Do note that Green knobs are what matter, red knobs are accessible in-game regardless of your choices in Blender. The main reason they exist is for me to test that things are working properly. I recommend choosing a hairstyle and ears, then sliding the armor to full and choosing armor ears and a visor armor, if you want either. Armor ears will only be shown when the “Full Helmet” option is selected in VRChat. Both the armor and unarmored models will be exported regardless of how the model is displayed, but Unity has the armor hidden by default. Therefore, to make sure all animations are working properly, I highly recommend sliding the armor back to off when exporting, and keeping the clothes on if you are exporting the “casual” version. Body sliders should also be reset before export.

## Pack

To optimize and keep things somewhat ordered, I’ve made this slider to choose between the armored version, the casual version and the “raw” version, which is mainly for Quest. Moving this slider will hide or show the pack’s respective menus and sliders. Please understand that due to the complexity of this model, the Casual outfit cannot be used with the armor.

Also note that the face rig should generally only be used inside Blender and should be kept to “off” on export. The face rig is NOT NEEDED for face tracking or VRChat. The face tracking on this model uses blendshapes.

 If you ever need more visual clarity, you can go to the Armature tab and show/hide certain bones.
 
![[Proto_Blender_BoneCollections.png]]

>[!Note] 
>Some of the more experienced Blender users will notice the purple highlights on the viewport and render display. This is to show that it is being controlled by drivers. It will also prevent you from manually changing them. If you want to access certain things without having to deal with the menu, you can right click any purple icon and click “Delete driver”. There are many different things being affected by these drivers; including bone layer visibility, Shape keys, Mask modifiers and the “Deform” and “hide” value of bones. I would not recommend messing around with this unless you know what you are doing. Explanations for how this all works will be provided at the end of the guide.

## Exporting the Custom Protonoid

Assuming the sliders are set to options that you’re happy with, then you’re almost done. If you were to export now, the model will be very unoptimized. There’s just a thing or two left to do that will ensure everything will work great.

Before we begin though, keep note of which option you’ve chosen in the hierarchy. You’ll know which one when it’s highlighted like so:

![[Proto_Blender_Visible.png]]
## Joining the options with its associated mesh

>[!danger] **This is EXTREMELY important.**
>We need to combine all the options you’ve chosen in the `Body` section into one Body mesh, and all the Helmet options and `A_GF/A_Sword` into the Armor mesh. 

**Go back to Object mode**, make sure nothing is selected by clicking in empty space. In the **HIERARCHY**, click all the meshes in the Body section while holding **CTRL**, **and make sure you select Body LAST**. **Do NOT select the Armature/Bones**. You can undo a selection with CTRL+Z.

You should have something that looks like this:

![[Proto_Blender_MergeBody.png]]

**With Body selected last**, put your cursor in the SCENE/VIEWPORT area, (not the hierarchy), then press CTRL+J to join the meshes into the Body.

>[!tip]
>Repeat this process for the Armor section, until you’re left with only Body and Armor. Do not merge these two together.

![[Proto_Blender_Merged.png]]

When merging, things might have appeared on the model. This is normal and should be ignored.

>[!Warning] **Do note that the HUD should not be merged with anything.**

You are now ready to export the model! However, you need to export in a certain way in order for unity to interpret the model correctly and to ensure useless bones are not exported.

Select everything currently visible in the scene. Put your mouse in the viewport and press “A” on your keyboard until everything visible has an orange outline.

![[Proto_Blender_Merged2.png]]
## Export Settings

With everything visible selected, go to the top left and click `File > Export > FBX`.

![[Proto_Blender_ExportFBX.png]]

You need to save the FBX somewhere outside of your Unity project for the moment. Name it “Protonoid”. If you want to export it directly into the Unity project, make sure to replace the matching FBX file in `Assets > TDR_Protonoid > FBX`

![[Proto_Blender_Export_Settings.png]]
### Export settings Explained (Optional)

We need to make sure that only Selected Objects (or what’s visible) are exported, otherwise the entire project, including the substance setup, will be exported. We don’t want that to happen. Make sure it is CHECKED

We want the “Apply Scalings” option to be FBX Units scale, because otherwise, Unity will interpret scaling wrong, and you will end up with a grotesque stick figure.

We want “Apply modifiers” UNCHECKED, because I used mask modifiers in the project to make certain vertices invisible using the customize menu, which allows things to be hidden without toggling their viewport visibility, and exporting with apply modifiers on will delete those vertices, which aren’t supposed to be deleted.

We want to export with only Deform Bones CHECKED, because some options like hair and ears have unique sets of bones that are useless depending on what you chose and will only make your avatar unoptimized. I have used drivers to automatically set the deform value to “off” on bones that are not needed for your chosen options. they will be discarded on export thanks to this option.

Leaf bones add extra bones at the end of each chain of bones. This is normally used to get the endpoint position of a bone, as Unity can only tell where a bone starts. This is not needed and would create unnecessary bones that will hinder performance. leave it UNCHECKED

I have created all visemes and poses for the bones using animations in blender, in case I needed to access them later. Having “Bake Animation” on would export these animations. These are not needed as the required animations are already in Unity. Exporting with this option active might pose your avatar in an undesired way on export, and will take significantly longer to export. Leave it UNCHECKED.

---

>[!tldr] Importing your custom Protonoid to Unity
>Once you've exported from blender, continue to [[Import to Unity|Importing your custom Protonoid into Unity]]
