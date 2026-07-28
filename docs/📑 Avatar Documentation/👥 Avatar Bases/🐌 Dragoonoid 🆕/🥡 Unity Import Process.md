---
weight: 3
---
If you didn’t export it directly into the FBX folder in Unity, simply browse to your Dragoonoid’s project folder in your file explorer (not inside Unity) and OVERWRITE the existing Dragoonoid FBX with the one you exported from Blender. All the useless bones will be discarded. This should leave you with an avatar that only has the needed Physbones and regular bones. I set it up in a way that makes it so that you are able to overwrite the FBX more than once.

Unfortunately, you cannot replace the FBX directly inside the Unity application, as it will instead create a duplicate version with _1 at the end, which is why we need to do it outside of the application. 

In Unity, browse to Assets>TDR_Dragoonoid>FBX, right click “Dragoonoid” and click “Show in Explorer” or “Open Containing Folder” to open the folder it is contained in.

![[Dragoo_OpenFBX.png]]

You can now take the custom Dragoonoid FBX that you exported and replace the one in this folder with it.

![[Dragoo_ReplaceFBX.png]]

We’re almost there!

---

## Fixing import issues

If you’re noticing some issues, I’ll try going over things that might go wrong to fix them.

If your avatar is stuck in T-pose in VRChat, you might have forgotten to export the Armature, and might have to recreate the Unity project. If you still have the project open, it might not be too late, export it correctly, and then reload the scene without saving. If constraints, physbones and contacts reappear, then everything should be fine.

Though most likely, you might end up with something trivial like this:

![[Dragoo_WrongMaterial.png]]

As you can see, the material does not match the current hairstyle. This is due to Unity assigning materials slots based on the vertex order. If that order changes, there’s no telling which material slot will be assigned.

It shouldn’t be too much of a hassle to fix. Go to Assets>TDR_Dragoonoid>Materials to find all the materials. They should be all named accordingly. You should have one material for the Body, one for the Face, one for Goo, one for misc (like the tail), and then the Hair.

if one is mismatched, simply drag and drop it onto the corresponding mesh.

Here’s how the hairstyles SHOULD look like:

| Hair01                 |
| ---------------------- |
| ![[Dragoo_Hair01.png]] |
| Hair02                 |
| ![[Dragoo_Hair02.png]] |
| Hair03                 |
| ![[Dragoo_Hair03.png]] |

For the Body, This is shown in the inspector when clicking the Body mesh:

![[Dragoo_Unity_MaterialSlotsBody.png]]

These can easily get scrambled if any material is removed or changed between exports of the FBX. 

## Adding the correct physbone settings

Each hairstyle has its own physbone settings, I've provided a folder with all 3. You'll need to drag and drop the matching one onto the avatar's prefab.