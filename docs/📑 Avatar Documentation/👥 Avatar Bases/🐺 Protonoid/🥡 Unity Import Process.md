---
weight: 7
---
>[!warning]
>If you're unfamiliar with Unity, head over to the [[🟥 Unity And VCC Setup]] Section.

>[!note] 
>This section of the guide assumes you've already set up the Unity Project and customized the model in Blender.
# Replacing the FBX
Using your exported FBX file, simply browse to your Protonoid’s project folder in explorer (not inside Unity) and OVERWRITE the existing Protonoid FBX with the one you exported from Blender. All the useless bones will be discarded. This should leave you with an avatar that only has the needed Physbones and regular bones. I set it up in a way that makes it so that you are able to overwrite the FBX more than once. Just make sure to include the HUD when you export, or else the parent constraint present on it might disappear.

Do note that you will need to name your .FBX file a certain way in order to replace it. “Basic” refers to the Armored version, “Casual” refers to a version that has clothing, and “Skull” uses the Skullhead.

Unfortunately, you cannot replace the FBX directly inside the Unity application, as it will instead create a duplicate version with _1 at the end. Which is why we need to do it in Explorer. In Unity, browse to Assets>TDR_Protonoid>FBX, right click “Protonoid” and click “Show in Explorer” to open the folder it is contained in.

![[Proto_Unity_ShowInExplorer.png]]

You can now take the custom Protonoid FBX that you exported and replace the one in this folder with it. (V2 will have multiple FBX files here rather than just the one like in this picture)

![[Proto_Unity_FBXOverwrite.png]]

We’re almost there!

---

## Fixing Import Issues

I’ll try going over things that might go wrong.

If the armor is showing up by default, you might have accidentally merged the armor into the body. If the avatar disappeared, you might have forgotten to uncheck “Apply modifiers”. If your avatar is stuck in T-pose in VRChat, you might have forgotten to export the Armature, and might have to reimport the Unity Package. It might not be too late, export it correctly, and then reload the scene. If constraints, physbones and contacts reappear, then you're good to go.

Though most likely, you might end up with something like this:

![[Proto_Unity_HairWrong.png]]

>[!note] 
>Your avatar’s head might also have disappeared if using the casual pack, due to the material order changing.

It shouldn’t be too much of a hassle to fix. Go to Assets>Materials to find all the materials. They should be all named accordingly. You should have one material for the body, one for the Armor, and one for the Hair.

if one is missing, simply drag and drop it onto the corresponding mesh.

For the Body, the first slot should be the Face, then Body, then Hair.

![[Proto_Unity_BodyMaterialSlots.png]]

For the Armor, it should be Armor, InfinityPoiyomi and Transparent.

![[Proto_Unity_ArmorMaterialSlots.png]]

For the Casual pack’s body, it should be something like this. If VirtualFace is in the wrong slot, it will make that mesh invisible.

![[Proto_Unity_BodyMaterialSlotsCasual.png]]
## Locking in your preferred settings

Are you tired of having to customize all your settings again when your avatar gets reset? You can adjust the default value of each parameter by looking at the parameters file in the “menus and animator layers” folder, then looking for which version you’re using, and then opening the corresponding Parameters file.

![[Proto_Unity_ParameterList.png]]

Here, you can change the numerical value or check which option you want on by default, and you shouldn’t have to worry about having to re-customize again once you reset your avatar.

---

That should be it! That is, unless you want custom textures.

>[!success] Texturing your Protonoid
>Continue to [[📑 Avatar Documentation/👥 Avatar Bases/🐺 Protonoid/📗 Substance Painter Projects|📗 Substance Painter Projects]]
