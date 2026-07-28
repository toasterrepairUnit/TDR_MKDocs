---
weight: 0
---
>[!info]
>This section talks about the various systems or interactions that are part of the avatar, going into detail about how it functions for people trying to modify the model, or learn more about how it functions.

# Snap Flame
When you make a finger point, then finger gun gesture on your right hand, a flame should appear. This used to work reliably, but something changed along the way in the SDK and now it seems very unreliable.

# Flamethrower
Bringing the snap flame close to your mouth will let you breathe fire. The sweet spot is a little small.
# Wing & Tail Puppet
Allows you to control the position of the tail an wings in the Radial Menu

# Wing and Tail Idle animations
The wings will randomly flap and the tail will sway based on random parameter values using parameter drivers.

# Mood
Provides a quick way to access all finger gestures without using finger gestures.

# Eye and Body Hue
Allows a very basic hue slide for the body color and eye color.

# Finger position bug
The Drakonoid shipped with custom hand poses. Along the way, VRChat decided to use SteamVR's hand rig, which drastically changed the muscle limits associated with finger bones. 
This may be fixed by clicking the FBX file and going to Rig>configure and tweaking the finger min and max values. Resetting limits may fix it, but I haven't gone back to test this. I apologize for the inconvenience.