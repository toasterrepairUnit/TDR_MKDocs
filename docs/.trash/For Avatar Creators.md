Here, I’ll include tips and tutorials for certain features I’ve used throughout this project. Do note that I’ve also included parts of the guide from the Drakonoid, so things might look different than in the Protonoid.

# The Substance Painter setup

In the Blend file, you’ll notice that I included a collection for the Substance Painter project. All it is is just the exact way I’ve exported the project for Substance. This makes it a LOT easier to make any kind of change with the UVs. I could completely change the UVs, and with how Substance Painter works, I wouldn’t have to redo any of the painting work I’ve done. In other words, YOU could also make your own changes to the UVs. you could remove options that you don’t want to use, and use the free UV space to add your own custom mesh UVs to certain materials. Unfortunately, in order to lessen the processing time on substance, some projects have some layers imported as a texture, which prevents strokes from being saved.

---

# How did you make the Customize menu in Blender? (Advanced)

This section is aimed at any model maker that might want to make their own customize menu in Blender, as I do want it to become a standard for more complicated models that have a lot of options, and for model makers that want their models to be more optimized.

I know it might seem really, really complicated, but it’s not that much different from how animator layers work in Unity. I heavily recommend doing this at the very end of your project, as it makes editing a bit harder, since you’ll have to go through the menu to edit anything.

## Parameters

That’s right! Just like in Unity, we have Parameters in Blender. The difference is that in Blender, Parameters are tied to things like objects or bones. For The Protonoid, I put all the parameters on the armature itself (That makes it more easily accessible). If you select the armature and click the Data tab (the stick figure) and scroll down to custom properties, you’ll see all the parameters I created. You can see integers and Floats, which you should be familiar with. You can even set the maximum, minimum, and default value! If you want to make your own parameter, just click “new”. Do note that when creating parameters, you need to CLICK “ok”, pressing enter won’t accept the settings you’ve changed, and moving your mouse away from the window will cancel everything.

![[Pasted image 20260310145935.png]]

## Drivers

“Ok, I got a parameter. What now?”

You can use that parameter to change anything in the Blender file! All you need to do is right click the parameter’s value and click “Copy as new driver”

![[Pasted image 20260310145941.png]]

### What the hell is a driver?

Drivers are like links between values. Think of them like transition conditions in Unity’s animator layers.

![[Pasted image 20260310145945.png]]

For this example, we’ll use the “disable in viewport” option. Make sure the option is visible using this filter!

Next, We right click on the viewport visibility for the object we want to control and paste the driver. For this instance, we’ll use “ChestFluff”.

![[Pasted image 20260310145950.png]]

You’ll notice that once you paste the driver, it turns purple. Great! You won’t be able to manually change the value anymore, though. You can still hide it using the eye icon, however. Now that that’s done, we can begin to edit the driver by right clicking it and clicking “Edit Driver”

![[Pasted image 20260310145955.png]]

This is the more complicated part, but don’t give up! it’ll all make sense soon. For this to work, we need a scripted expression, not an averaged value. This is usually the case if you need to make something like a toggle.

![[Pasted image 20260310150011.png]]

You’ll see this new box appear. This is where the magic (and pain) begins. Technically, this is scripting in python, but you don’t need to know that much about it to use it! It’s really just like Unity conditions, just formatted slightly differently.

First, you need to think about which value gives the effect that you want. It tends to be either 0 or 1. “0” for viewport visibility means that it is visible. 1 means it is hidden. (weird, I know.)

so we first tell it we want our object to be visible (0) when New_Parameter is set to 1.

`0 if New_Parameter == 1`

great! but it’s not over. we need to tell it what to do when New_Parameter is not set to 1.

`0 if New_Parameter == 1 else 1`

Think of it like saying “set it to visible (0) if our parameter equals 1, otherwise hide it (1)”. It might be a little weird to get used to, but it won’t get that much more complicated.

Python has a few different statements you can use. == for equals to, != for NOT equals to, bigger than (>=), smaller than (<=), etc. You can also use “and” and “or” statements, but make sure to reiterate which parameter you are referring to after using these statements. For example:

`0 if New_Parameter == 1` or `New_Parameter == 2 else 1`

![[Pasted image 20260310150017.png]]

Now that we have our toggle, and it turns visibility on or off, we can test it using the parameter we made. setting it to 1 should make it visible. Setting it to 0 should hide it.

You can use multiple variables, but in order for Blender to use them, you need to tell it where that variable is located. This is where the “path” comes in. You can copy the path of a variable by right clicking that parameter and clicking “copy data path” then pasting it in the “path” section of the driver. You also need to tell it that it’s on the Armature. Since we used “copy as new driver”, we didn’t need to do that whole process for the first variable, but you’ll need to for every new variable.

![[Pasted image 20260310150022.png]]

Normally, if you want something to be hidden in the viewport, you usually want it to be hidden in the render view. Thankfully you don’t have to make the same driver over again. you can right click the driver and copy it, then paste it onto the “disable in renders” function.

![[Pasted image 20260310150025.png]]

You can make it drive Object visibility, Render visibility, but also Blendshapes, Bone layer visibility, and most importantly for avatar creators,, the Deform value of certain bones.

Bone layer visibility is kind of optional, but it’s good for organizing. There is a free addon called [Bone Manager](https://fin.gumroad.com/l/STdb) that lets you organize bones. Blender can technically already do this, but it isn’t exactly intuitive. this addon lets you name layers, toggle visibility and lets you quickly move bones from layer to layer. Drivers can change the visibility of bone layers, but for the scripted expression, this time 1 is “show”, and 0 is “hide”.

Blender recently changed the bone layer menu to be much more intuitive, and now works similarly to this addon.

“Why would I want to use a driver to toggle the deform value of a bone?”

This is a little situational. Having a lot of bones that are unused is not exactly optimal. For this model, I have, for instance, a few different sets of bones for the ears. Having all of them on when only 1 set is needed would be unoptimized. So, I toggle the deform value to off using a driver when not in use. Because of the export settings I showed, only bones with their deform value set to “on” are exported, and so unused bones are discarded on export. Unfortunately, If you want to drive the deform value of a bone, you’ll have to copy and paste a driver on every affected bone. Like, manually.

---

## The Menu

Making a menu is a little tricky, and kind of optional since one can just change the parameters directly, but it makes it slightly easier to access and is pretty common in animation rigs.

You can make a menu and knobs like mine using custom shapes. What this means is that you can use vertices and edges and just build your UI out of simple shapes. I heavily rely on the grid that’s on the ground to make it easier on myself. You can use the text tool and convert it to mesh, then merge it with the menu. Don’t make the knobs on the same object, though! that will be used by another bone.

![[Pasted image 20260310150030.png]]

Once it’s done, you can give a bone that appearance by clicking a bone in pose mode, going to bone properties and viewport display. Note that you generally should not change the scale here, as it’ll make it harder to align knobs later, since it won’t fit the grid otherwise.

![[Pasted image 20260310150034.png]]

You should then lock all of its transform values so that the menu can’t move.

![[Pasted image 20260310150037.png]]

For the knobs, It’s the same process for making them, but each knob is another bone that is a child of the menu bone. You can try and place it at the start of the slider in edit mode (Or wherever the default value is). Use the grid to make it match the slider as much as you can. You can change the scale of the knobs from the custom shape menu, but I wouldn’t mess with the location of them. Be aware that a bone’s length determines the menu and knob size. Try to keep the length of the bone a round number.

Once a knob is properly placed using edit mode, you can go back to pose mode and lock all of its values except for the X location.

![[Pasted image 20260310150041.png]]

While we’re at it, bring the knob to the end of the slider, and take note of where it rests in the X location. in this case, it’s 0.36 m

![[Pasted image 20260310150044.png]]

Add a limit location constraint, set its minimum x to 0 and its maximum x to the value it was at the end of the slider. we also want it to affect transform, otherwise the x value will keep increasing past the limit, and will only visually stay at the limit. Set the owner to local space, so that it actually starts at 0.

Now, it’s time to make a driver drive a driver.

![[Pasted image 20260310150051.png]]

Right click and copy the x location of the knob as a new driver.

![[Pasted image 20260310150054.png]]

Then paste it onto the Parameter we created. This time, instead of making a scripted expression, we’ll play with the drivers editor.

![[Pasted image 20260310150101.png]]

Ignoring all of my other parameters, you’ll end up with this graph. Hiding everything but the value you want might be needed for clarity. Now, because the x location value of our knob at the end of the slider isn’t 1 but instead 0.360, we’ll need to move that white dot left so that once the value on the X axis reaches 0.360, it’ll have a driver value of 1. I recommend using the F-Curve tab to move the keyframe to a specific value on the  X or Y axis. Note that the F-curve tab reflects the position of the currently selected keyframe (the white dot) on the graph.

![[Pasted image 20260310150105.png]]

If the f-curve menu seems too complicated, you can also just move the key up until it reaches the desired value, but that’s a bit dirty.

And that’s it! you should have a working knob that controls your parameter. You can repeat the process for every slider you want to make.

If you want to have custom colors for your menu, you can use bone groups. Select all the bones you want to change the color of and create a bone group in the Armature tab, then click “assign”. You can use the drop down menu to change the “theme” of the bones, or make your own!

Note that blender recently changed this feature, but still works similarly, where bone groups and the layers system have been merged.

![[Pasted image 20260310150108.png]]

This should cover just about everything. Don’t be afraid to look at the drivers I made to try and understand them.

## Twist bones

I’ve mentioned these before, but never had a proper tutorial for them.

Twist bones greatly improve deformation on bones like the thighs and forearm. They work by splitting the rotation across 2 bones. Normally, in 3D software, twist bones tend to be part of the same chain, like: Forearm>Twist Bone>Hand. In VRChat, we shouldn’t do this. Unity’s humanoid skeleton is sensitive to things interfering with the intended chain of bones.

But there’s a workaround. The Hand just needs to not be a child of the twist bone. That way, the intended bone chain is intact.

So, in short, if you want to make twist bones, it’s pretty simple. Start by duplicating the bone you want the twist bone on. Right click to cancel any translation that might occur. This will be the twist bone. In order to more easily differentiate the two, you can select the end of the twist bone and make it smaller by moving the END of it in “normal” mode

![[Pasted image 20260310150113.png]]

![[Pasted image 20260310150117.png]]

The next step is to fix the parenting. By default, duplicating a bone gives it the same parent, so you’ll have to change the twist bone to be a child of the original bone, in this case, the forearm.

![[Pasted image 20260310150121.png]]

You will also need to rename the bone. Keep in mind that the name is important, as Unity interprets the bone chain in alphabetical mode. We can technically change the order of bones by unpacking the prefab, but generally, you want to avoid unpacking anything. It’s better to name the twist bone something that comes AFTER the original bone’s name alphabetically, or else you’ll get an error by the VRC SDK about possible problems with rotations. Some people use Z_ as a prefix to ensure it comes last, I tend to use MCH_.

![[Pasted image 20260310150124.png]]

Once that’s done, it’s time to fix the weight painting. Look for the vertex group of the original bone.

Duplicate it, and name the copy the exact same thing as the twist bone you made.

Now both the twist bone and the original bone have the same weight painting. Make sure you do this for both left and right sides of your model.

![[Pasted image 20260310150128.png]]

![](file:///mnt/Scratch2/Downloads/Protonoid%20Guide/images/image47.png)

![[Pasted image 20260310150132.png]]

[(Image source)](https://www.google.com/url?q=https://www.oreilly.com/library/view/learning-blender-a/9780133886283/ch11lev2sec3.html&sa=D&source=editors&ust=1773168855271193&usg=AOvVaw2Y7p3-4Sm8ISOOsI_x0l_n)

Next, you enter weight paint mode and use the gradient tool to remove weight. On the twist bone, remove weight from the TAIL of the bone, the part closer to the hand for instance. On the Original bone, remove weight from the HEAD of the bone. The part closer to the elbow.

![[Pasted image 20260310150145.png]]

![[Pasted image 20260310150149.png]]

Left: Forearm. Right: Twist bone

When you’re done, they should gradually blend into each other somewhat smoothly. Keep in mind the gradient tool might not mirror properly. With symmetry on, use the smooth brush with low strength to mirror things to the other side.

That should be it for Blender! If you want to test it IN Blender, you’ll need to use constraints. In pose mode, add a copy rotation constraint to the twist bone with these settings:

![[Pasted image 20260310150153.png]]

Once in Unity, add a rotation constraint to your twist bone with these settings:

![[Pasted image 20260310150157.png]]

You can play around with the weight to your liking. REMEMBER TO UNCHECK X AND Z IN THE CONSTRAINT SETTINGS.

Setting the source as the Hips will PREVENT the bone from rotating on the Y axis. Freezing the other axes will let the twist bone follow the forearm.

The reason we don’t just use the forearm as the parent (set to -1) is that due to how rotations work, there’s an issue that occurs when the values cross over from positive to negative or vice versa. Our twist bone will “flip” once it reaches a certain threshold. By using a bone like the hip, which for some reason has very little rotation, it instead halves the value of the parent’s rotation, regardless of whether or not it’s negative or positive, because it’s always halfway between 0 and the parent’s value. There’s still a flip that occurs once it crosses 360 degrees, but in my experience, it’s so far from the resting position that you have to REALLY twist it to notice it.

That’s all for twist bones. It works best on Forearms, Upper Arms and thighs. Keep in mind that with the VRC constraints update, you can put about 100 constraints on your avatar before it affects ranking, which is really generous.

For corrective bones rather than twist bones, which you would use on elbows, butts or knees, it’s pretty similar. Instead of being a child of the forearm, it would be the same child as the forearm (in this case, upper arm), and the constraint would have the forearm in the source instead of the hips. Unlike twist bones, none of the rotation axes should be frozen when making corrective bones. Make sure the corrective bone doesn’t point “outwards” and instead has the same orientation and position as the bone it rotates with, or else rotations won’t match properly. This isn’t nearly as effective as corrective blendshapes, though, especially for knees.

## Corrective blendshapes

Like twist bones, corrective blendshapes help greatly with deformation, at the cost of needing a sender and receiver slot on your avatar. They are common on knees, elbows and shoulders but can be used in a lot of different places.

![[Pasted image 20260310150202.png]]

To get started, pose your avatar with symmetry OFF in a position where you want the corrective blendshape to happen. Create a new blendshape (I tend to name any corrective blendshape with the prefix “Cor_”).

Go to sculpt mode and select your newly created blendshape.

![[Pasted image 20260310150206.png]]

(I’m using the Shapekeys+ addon, which looks slightly different)

When in sculpt mode, the blendshape you have selected is the one that gets affected by sculpting. If the blendshape isn’t set to 1, nothing will happen when trying to sculpt. Now, with your avatar posed and with symmetry set to off in sculpt mode, attempt to sculpt the shape you want the mesh to look like when the corrective blendshape is active. References here can help a lot.

![[Pasted image 20260310150210.png]]

Once you’re done, make sure no other blendshapes are active, and with the corrective blendshape set to 1, make a new shape from mix and mirror it to get the other side (assuming your avatar is properly symmetrical)

You can now export your model to Unity.

Once in Unity, you will need to make 2 animations. One for turning the corrective blendshape to 100, and one for when it’s at 0.

![[Pasted image 20260310150213.png]]

Then, add a receiver to whichever bone is appropriate for your corrective blendshape. For example, if you’re doing a corrective blendshape for a knee, the receiver would be in the top of the upper leg, and the sender would be on the bottom of the lower leg.

![[Pasted image 20260310150217.png]]

![[Pasted image 20260310150221.png]]

The position and size of the receiver and sender might need to be adjusted, but just keep in mind that the bigger the receiver, the smoother the transition, but if it’s too big, it’ll activate too early and look wrong. Think about where the receiver and sender will be when the expected position for the blendshape to trigger is reached. When the sender enters the receiver’s radius, it’ll begin the transition, and when it’s in the center, it reaches the blendshape’s max value.

![[Pasted image 20260310150226.png]]

![[Pasted image 20260310150229.png]]

Your sender and receiver will need a matching keyword and the receiver will need their own parameter name. These can be the same. Also, set it to proximity. Make sure “Allow others” is off so others can’t activate the blendshape.

![[Pasted image 20260310150233.png]]

With that done, go to your FX animator controller and create a new layer. Set the weight to 1, Then create 2 new float parameters. One that matches the receiver parameter you named earlier, and the other will be “One”. “One” will simply be there to keep the direct blend tree active and avoid having to do a layer for each and every corrective blendshape you have. In the parameter list of your animator layer, make sure “One” is set to 1, otherwise your direct blend trees won’t work!

![[Pasted image 20260310150236.png]]

![[Pasted image 20260310150241.png]]

![[Pasted image 20260310150244.png]]

![[Pasted image 20260310150248.png]]

Create a new blend tree. Inside it, set it to “direct” and add a new blend tree. In the direct blend tree, set the parameter used to “one”, and inside the new blendtree, use your corrective blendshape’s parameter name.

![[Pasted image 20260310150253.png]]

![[Pasted image 20260310150308.png]]

In the top slot of the blend tree, put the animation for when the blendshape is at 0, and in the second one, put the one for when it’s at 100. You should be able to test this in the preview by drag and dropping your model in from the hierarchy and moving the red bar left and right to make sure it works.

I’ve provided animations in the Unity project for testing these rotations. Put the animation in the base layer of the animator and assuming the FX layer is in the avatar’s animator, it should play during play mode.

If you’d like to know something I might’ve forgotten to talk about, tell me and I might add it to this PDF.