# If You Run into Trouble

:::info Page Description
Refer to this page if you suspect Marshmallow PB is not working correctly.  
(If it is working correctly, see [“How to Use/Advanced”](https://wataame89.github.io/documents-wataameya/en/marshmallowPB/howtouse/addition) or [“Q&A”](https://wataame89.github.io/documents-wataameya/en/marshmallowPB/QA).)
:::

### If Clothing Clips Through

Due to the nature of Marshmallow PB, some outfits will inevitably clip. Try the following countermeasures:

- **Limit Marshmallow PB’s functionality in VRChat.**
  - From the EX menu, you can use “Disable Compression Function”, “Switch to Normal PB”, and “Disable PB”.
  - You have to select it each time, but clipping caused by Marshmallow PB disappears.
- **Slightly reduce the chest shape key on the body mesh.**
  - Make the body mesh’s chest-size shape key slightly smaller than the clothing’s chest-size shape key (for example, body 90, clothing 100).
  - This is effective for many outfits.
- **Reduce the effects of Inertia and Parallel Bone.**
  - Lower Inertia’s Immobile value toward 1 and Parallel Bone’s parallel degree toward 0 to weaken their influence.
  - This is effective when clipping occurs during vertical motion.
- **Limit the chest bone’s angle.**
  - In the PhysBone Settings, reduce the value of “[LimitAngle (Angle Limit)](https://wataame89.github.io/documents-wataameya/en/marshmallowPB/howtouse/setup).”
  - This is effective when clipping occurs during large swings.
- **Make the chest squish shallower.**
  - In Anti-Penetration Settings, increase “[LimitColliderPosition](https://wataame89.github.io/documents-wataameya/en/marshmallowPB/howtouse/setup).”
  - In PhysBone Settings, lower “[MaxSquish](https://wataame89.github.io/documents-wataameya/en/marshmallowPB/howtouse/setup)” to reduce squish in the normal pose.
  - In Gravity Settings, lower “[Chest Squish Ease (On Back)](https://wataame89.github.io/documents-wataameya/en/marshmallowPB/howtouse/setup)” to reduce squish when lying on your back.
  - “LimitColliderPosition” takes priority over the other two, so in most cases changing only this parameter is enough.
  - This is effective when clipping occurs only while the chest is squished.
- **Turn off the squish function.**
  - Enable “[Disable Squish Function](https://wataame89.github.io/documents-wataameya/en/marshmallowPB/howtouse/setup).”
  - You can also toggle it from the EX menu in VRChat.
  - This is effective when clipping occurs only while squished and you don’t mind losing deformation.

### If “wataameya” Does Not Appear in the Right-Click Menu, or the Inspector Is Not Displayed

Check in VCC that Modular Avatar and Non-Destructive Modular Framework are installed.  
If they are installed, delete the marshmallow_PB folder once and re-import the latest version.  
If that does not fix it, please send us the red error text from the Console. (See [“Inquiries”](./5_howtocontact.md).)

If “MarshmallowPB” in the menu is grayed out and cannot be clicked, check that you have selected an avatar with a VRC Avatar Descriptor, and that marshmallow_PB_Setup has not already been added to it.

### If Marshmallow PB Is Not Being Applied

If `marshmallow_PB_Setup` still remains even after entering Play mode via Gesture Manager, Marshmallow PB has not been applied correctly.

#### If a message is displayed in the window

Check the installation steps again and fix the setup according to the message.

From ver2.0.6, the same message is also shown in the NDMF Console as a “marshmallow PB” error.  
In ver2.0.5 and earlier, the NDMF Console shows “A plugin has thrown an exception of type System.Exception. Please report this to the plugin author.”, but if the error text starts with `_Warning_` or `_Error_` (e.g., `System.Exception: _Warning_AdjustColliderPosition`), it is not a bug; it is a message telling you that the setup is not complete.

The most common messages are listed below. (The names starting with `_` are what the NDMF Console shows in ver2.0.5 and earlier.)

- “For non-supported avatars (no preset) …” (`_Warning_AdjustColliderPosition`): Shown for an unsupported avatar (no preset) when the collider position has not been adjusted. It is not a bug. Enable “For Unsupported Avatar/marshmallow_PB_L” under marshmallow_PB_Setup and align it with the chest. (See [“If Your Avatar Is Not Supported”](./2_howtouse/21_install.md#if-your-avatar-is-not-supported).)
- “… set the XYZ scale of the alignment collider (marshmallow_PB_L) to the same value.” (`_Warning_NonUniformScale`): Shown when the X, Y, and Z scale values of the alignment collider (marshmallow_PB_L) for an unsupported avatar differ. Set X, Y, and Z to the same value. (ver2.0.4 or later)
- “Breast bones are not specified.” (`_Error_BreastBoneNotSet`): Shown when the chest bones are not specified. Set your avatar’s chest bones in “Breast_L” and “Breast_R” of marshmallow_PB_Setup.
- “Parameters have not been initialized for version 2.0.0. …” (`_Error_NotInitialized`): Shown when the parameters have not been initialized for ver2.0. Press “Parameter Initialization” in marshmallow_PB_Setup.  
  In ver2.0.5 and earlier, it is also shown when the file of the selected preset is missing (when the Additional Preset has not been imported), so if initializing does not fix it, import the Additional Preset again.
- “The selected preset was not found. …” (ver2.0.6 or later): Shown when the file of the selected preset is missing (when the Additional Preset has not been imported). Import the Additional Preset, or select a preset again.
- “Marshmallow PB (old method) is set on your avatar. …” (`_Warning_RemoveOldPB`): Shown when a marshmallow_PB object remains directly under the avatar (for example, when it was already installed with the old method). Remove Marshmallow PB by referring to [“Reverting an Avatar That Has Marshmallow PB Installed” in “Q&A”](./4_QA.md#reverting-an-avatar-that-has-marshmallow-pb-installed), then install it.
- “The avatar is not set to Humanoid. …” (`_Error_AnimatorIsHuman`): Shown when the avatar is not set to Humanoid. Set the avatar to Humanoid, or turn off “Apply preset using chest bone as the base” in Advanced Setting.

If marshmallow_PB_Setup shows “The selected preset is not in this project.” (“This avatar is supported via DLC.” in ver2.0.5 and earlier) and the settings are not displayed, the file of the selected preset is missing.  
The same message is shown for avatars in the free Additional Preset ⓪, so import the corresponding Additional Preset.

#### If errors appear in the NDMF Console

For errors other than the above, some kind of issue has interrupted processing. Please copy the error code and send it in a [Booth](https://wataame89.booth.pm) message.  
However, errors that occur **when leaving** Play mode are unrelated to Marshmallow PB. Please send only the errors that occur **when entering** Play mode.

#### If no errors appear in the NDMF Console

Check that “Tools → NDM Framework → Apply on Play” is enabled.  
If it is enabled but Marshmallow PB still doesn’t work, check again for errors and contact us if necessary.

<!-- ### If There Is Excessive Shaking
When Marshmallow PB is pressed, there can be some jitter. Basically, increasing the Stiffness (resistance to deformation) will reduce this jitter.

### If an Error Window Appears
Most of the time, it’s because of an incorrect setup configuration. Please refer to the setup video and reconfigure. -->

### If the Chest Squishes on Its Own

If “Breast Interference with Other Players” is on, a bug may cause the chest to squish by itself even when not touched.  
In most cases, turning off “Breast Interference with Other Players” resolves the issue.

### If the Squish Animation Does Not Play

If another FX layer is assigned to the avatar, the squish animation may stop working.  
Assign an empty controller to the FX layer to restore the animation.

### If the Marshmallow PB Jiggle Feels Wrong

For avatars that have multiple PB components, the default settings may fail to delete all PBs, causing odd movement (for example, on Velle). In such a case, enabling “Delete All Child PBs” should fix the issue.  
For unsupported avatars, existing PhysBone or Constraint components that manipulate the same bones can interfere, so delete as many as possible before installing Marshmallow PB.  
Also check for components placed directly under the avatar root, not just under the chest bone.

### If the Positioning of Marshmallow PB Is Wrong (Mesh Breaks When Moving)

If the Marshmallow PB object has shifted for some reason, the mesh may break when moving.  
Either set it up the same way as for an unsupported avatar, or enable “[Use This Object’s Transform as Offset](https://wataame89.github.io/documents-wataameya/en/marshmallowPB/howtouse/setup)” and adjust the offset.

### If the Avatar’s Chest Mesh Twists or Breaks

If an avatar animation directly controls the chest bone, the chest mesh may twist or break (for example, on Lasyusha or Nepherisa).  
If replacing the FX layer with an empty controller fixes the problem, search for animations that manipulate the chest bone and delete or adjust them.

### If Only the Outfit’s Chest Twists or Breaks

If you are using VRCFury’s Armature Link, sometimes only the outfit mesh will twist.  
In that case, please use Modular Avatar’s outfit system instead.

---

### Avatar-Specific Issues

#### “Shinano” – Chest Jiggle Feels Wrong / Left and Right Are Different

For unknown reasons, a chest PB that should be removed ends up remaining.  
Deleting the chest PB in advance should resolve the issue.

#### “Kuronatu” – Marshmallow PB Does Not Work

For Kuronatu with the default chest size, the FX layer animation prevents the PB from moving.  
Deleting “Breast_DB” in Kuronatu’s FX layer should make it work.

#### “Rurune” – Strange Object Appears When AFK

Rurune’s AFK animation compresses the Armature, which conflicts with the Marshmallow PB constraints and leaves a stray mesh behind.  
You can handle this by moving the AFK animation underground. An animation fix patch is available [here](https://drive.google.com/file/d/1GFAQwwUsCjFp7VGXelsKM6SXsQ75dpNT/view?usp=sharing).

#### “Lasyusha” – Chest Twists

On Lasyusha, the FX layer animation manipulates the chest bone’s position, which can conflict with Marshmallow PB and cause twisting.  
In this case, set the “BreastPB Control” layer’s weight to 0 or delete the layer if unnecessary.

#### “Nepherisa” – Chest Twists

On Nepherisa, the FX layer animation manipulates the chest bone’s position, which can conflict with Marshmallow PB and cause twisting.  
In this case, set the “Bust Size” layer’s weight to 0 or delete the layer if unnecessary.

---

### Known Issues

#### “Cyclic dependency found for component VRCPhysBone …” Is Shown on the Upload Screen

This message is shown because the colliders are in a circular reference.  
It cannot be avoided due to the structure of Marshmallow PB, but it does not affect performance, so please keep using it as is if it works without problems.

#### Collider Detection Not Disappearing When Marshmallow PB Is Grabbed

When you grab Marshmallow PB, the collider’s detection may sometimes remain on.  
If you pull it away from the collider (for example by stretching it), the detection eventually disappears. Although unconfirmed, this is likely a VRChat-side issue.  
As of ver2.0, this function is disabled by default.

---

:::caution If Issues Are Not Resolved by This Page
Please see [Contact](https://wataame89.github.io/documents-wataameya/en/marshmallowPB/howtocontact) for further assistance.
:::

