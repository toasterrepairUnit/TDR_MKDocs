# Prerequisites
>[!warning] Unity Hub Required 
>- Unity Hub is required to allow VCC to install Unity. Go to the [Unity Hub page](https://unity.com/unity-hub) and scroll down to “Download for Windows” (or Mac). proceed through the installation process until it’s complete.
>![[Pasted image 20260310135442.png]]

>[!Warning] VRChat Creator Companion Required
> - Get The VRChat Creator Companion from [VRChat.com](https://vrchat.com/home/download)(Login Required)
>Download the Creator Companion and install by logging into to the VRChat website and going to the Download section. You should be able to see this:
>![[Pasted image 20260310142746.png]]

# Setting up the project

Once it’s installed, open the VRChat Creator Companion (**VCC**) and click “projects” then “create new project”

![[Pasted image 20260310142802.png]]-->
![[Pasted image 20260310142807.png]]


We’ll be using the 2022 avatars SDK for this project.

![[Pasted image 20260310142814.png]]


> [!Note] Poiyomi
> Older Unity versions (2019) might break certain functions of the avatar, such as constraints.

Give your project a name and pick a location to save it to. Then, click “create project”

![[Pasted image 20260310142818.png]]

The VCC might prompt you to download the right Unity version before you’re able to start, which it should be able to do for you. 

It did fail to install properly for me in the past, so a manual install might be required. If you get an error, you might not have Unity Hub installed. If you do have it installed and are still getting an error, try restarting VCC. It might take a while to install, so go get a snack or something.

Once the right Unity version is downloaded and installed, you might need to restart VCC in order for it to notice that it’s now installed. Other than that, you should be able to create the project.

## Packages
VCC allows you to keep track of tools and addons you might need in the SDK. For this model, we need Poiyomi for the avatar to function properly. In the github for Poiyomi, [there’s a link to the repo it uses for VCC](https://www.google.com/url?q=https://poiyomi.github.io/vpm/&sa=D&source=editors&ust=1773168855137602&usg=AOvVaw1NaOmgDcZx8m68R3uiJ-eL).

Click “Add to VCC” and your browser should prompt you to open the link in VCC.

![[Pasted image 20260310142826.png]]

Poiyomi’s VPM repo should then appear in your list of packages.

![[Pasted image 20260310142831.png]]

Now, all you need to add Poiyomi to your project is to click “manage project” in the Projects list.

![[Pasted image 20260310142834.png]]

Then in the manage packages list, you should click the + sign on “Poiyomi Toon Shader” to add it to the project.

![[Pasted image 20260310142837.png]]

Great! Now everything should be set up properly to import the package.

>[!Danger] Poiyomi Updates
>DO NOTE THAT POIYOMI MIGHT UPDATE AND BREAK CERTAIN THINGS. 
>If any issues occur, try using Poiyomi 8.1.167 for V1 or 9.0.61 for V2

## Importing the Protonoid package
You can either drag and drop the Protonoid Unity Package into the “Assets” section, or go to Assets>Import Package>Custom Package and browse to the Protonoid package.

Do not import the Protonoid package if you haven’t installed Poiyomi first, (shown in the previous section)

The avatar might not render properly otherwise.

![[Pasted image 20260310142843.png]]

Once the package is imported, you might notice that nothing’s there. This is normal, as we need to open the Scene first. Look for a folder named “scene”. In V1, open Protoscene. In V2, you can drag and drop all the scenes into the hierarchy, or just the one you want to upload. Note the name of the scene at the bottom when clicking one. “Basic” refers to the original armored version. “Casual” refers to the version with clothes. “Skull” uses the skullhead model.

# Scene files
You can find the scene files for V1 under:
`Scene > ProtoScene`

and for V2
`Scene > TDR_Protonoid_Basic`

![[Pasted image 20260310142848.png]]

Keep the names of each area in mind, as they are important to navigating Unity.

---

>[!tldr] Customizing your Protonoid
>If you want to customize your Protonoid’s hair style or ears, continue to the [[Blender]] section.

>[!check] Uploading to VRChat
>For instructions on uploading, visit [[Uploading the model]]