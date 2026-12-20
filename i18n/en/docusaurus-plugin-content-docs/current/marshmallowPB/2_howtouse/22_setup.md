# Configuration Panel

---

<!-- ### General Setting -->

<img
src={require('/img/marshmallowPB/setup/Intro.png').default}
style={{ width: '80%' }}
/>

#### Language

Sets the language. English, Korean, and Chinese (Simplified) are supported.

#### Parameter Initialization

Resets the parameters being edited. (The avatar preset and breast bone settings are kept.)

---

### Basic Setting

<img
src={require('/img/marshmallowPB/setup/BasicSetting.png').default}
style={{ width: '80%' }}
/>

#### Preset

This is where you select the avatar preset.  
If there are many presets and you can’t find yours, press the down arrow to show the rest.  
From ver2.0.5 onward, you can type an avatar name into the search box of the list to narrow it down.

#### Breast_L / Breast_R

Select the avatar’s breast bones.

#### Breast_big(blendshape)

For supported avatars, set the value of the **shape key that makes the chest larger**.  
However, if the preset name includes a shape key name, set the value of that shape key.  
For an unsupported shape key, set it up the same way as an unsupported avatar.

#### Y scale value of the breast bone (Transform)

Enter only the **Y scale value** of the breast bone. (X and Z are not needed.)  
It is fine if the X, Y, and Z scale values differ.

---

### PhysBone Setting

<img
src={require('/img/marshmallowPB/setup/PhysBoneSetting.png').default}
style={{ width: '80%' }}
/>

#### PB Preset

Select a PB preset.  
The default presets come in three types, “Smooth”, “Jiggly”, and “Bouncy”, each with three levels of hardness.  
As described later, you can also add presets.

#### Pull (Shape Restoring Strength)

Adjusts how strongly the PB tries to return to its original shape.

#### Momentum (Spring Strength)

Adjusts the spring strength of the PB.

#### Stiffness (Bending Stiffness / Wobbliness)

Adjusts how hard it is for the PB to bend (how little it wobbles).

#### Gravity (Gravity Strength)

Adjusts the strength of gravity applied to the PB.  
Note: Setting this above the default value may cause the shape to break.

#### GravityFalloff (Shape Retention Against Gravity)

Adjusts how much the PB keeps its shape against gravity.  
As it moves away from the initial angle, the effect weakens and gravity has more influence.

#### Immobile (Immobility)

Adjusts how resistant the PB is to movement.  
It does not affect the behavior when the collider is pressed by hand.

#### ImmobileType (Immobility Type)

The type of immobility of the PB.  
With All motion, the Immobile value applies to all motion; with World, it applies to stick movement and jumping.  
With World, Immobile is forced to 0 for normal motion, so use All motion in most cases.

#### LimitAngle

Sets the upper limit of the angle the PB can move.

#### LimitRotation (Angle Offset)

Sets the offset of the PB’s movable angle.  
It can be set for X, Y, and Z individually and is applied symmetrically to the left and right.

#### CollisionRadius (Collider Size)

Sets the size of the collider.

#### AllowCollision (Allow Touching)

Sets who is allowed to touch Marshmallow PB (yourself / others).

#### StretchMotion (Stretch Ease)

Adjusts how easily the PB squishes and stretches due to movement (inertia).  
With a larger value, the chest deforms more strongly by inertia when moving forward and backward.

#### MaxStretch (Maximum Stretch)

Sets the maximum stretch amount of the PB.  
With a larger value, the chest stretches longer when grabbed.
Setting it to 0 disables stretching.

#### MaxSquish (Maximum Squish)

Sets the maximum squish amount of the PB.  
A larger value lets the chest squish deeper; a smaller value makes it shallower and makes clothing clipping less likely.  
Setting it to 0 disables squishing.

#### AllowGrabbing (Allow Grabbing)

Sets who is allowed to grab Marshmallow PB (yourself / others).

#### AllowPosing (Allow Posing)

Sets who is allowed to pose (fix in place) Marshmallow PB (yourself / others).

#### GrabMovement (Grab Behaviour)

Adjusts how well the PB follows when grabbed and moved.  
The larger the value, the more closely it follows the hand.

#### SnapToHand (Snap While Grabbing)

Sets whether the PB snaps to the hand when grabbed.

#### Collider

You can set up to 10 colliders that interact with the PB.  
Some presets set them automatically. (e.g., arm colliders)

---

### Inertia Setting (Inertia / Pseudo Multi-Bone)

<img
src={require('/img/marshmallowPB/setup/InertiaSetting.png').default}
style={{ width: '80%' }}
/>

#### Enable Inertia (Inertia / Pseudo Multi-Bone)

Enables the Inertia (inertia / pseudo multi-bone) function.  
When enabled, in addition to the movement of the main bone, a behavior in which the jiggle lingers due to inertia is added.

#### Parameters

Same as PhysBone.  
How the jiggle lingers is determined by the inertia / pseudo multi-bone PB settings relative to the main bone’s PB settings.  
In most cases, changing Pull, Momentum, Stiffness, and Immobile is enough.

---

### Parallel Bone Setting

<img
src={require('/img/marshmallowPB/setup/ParallelBoneSetting.png').default}
style={{ width: '80%' }}
/>

#### Enable Parallel Bone Function

Enables the parallel bone function.  
When enabled, the breast bones are kept parallel, giving a heavier-feeling movement.

#### Vertical Parallelism

Sets the vertical parallelism of the breast bones.  
Because the chest is in wide contact with the torso vertically, a value higher than the horizontal one is appropriate.

#### Horizontal Parallelism

Sets the horizontal parallelism of the breast bones.

#### Parallelism Reinforcement During Squish (Vertical)

Sets how much the vertical parallelism is reinforced when the chest is squished.  
While squished, changes in angle are suppressed and the parallelism is emphasized further.

#### Parallelism Reinforcement During Squish (Horizontal)

Sets how much the horizontal parallelism is reinforced when the chest is squished.

---

### Gravity Setting

<img
src={require('/img/marshmallowPB/setup/GravitySetting.png').default}
style={{ width: '80%' }}
/>

#### Enable Gravity Function

Enables the gravity function.  
When enabled, the chest squishes when the breast bones face up (lying on your back) and sags when they face down.

#### Squishability

Sets the maximum squish of the breast bones caused by gravity.  
A larger value squishes deeper; at 0 it does not squish.

#### Sagging Tendency

Sets the maximum sag of the breast bones caused by gravity.  
A larger value stretches longer; at 0 it does not sag.

#### Flow Angle (Squish)

Sets the angle at which the breast bones flow outward when squished by gravity.

#### Flow Angle (Sag)

Sets the angle at which the breast bones move inward when sagging by gravity.

---

### Interference / Squish Setting

<img
src={require('/img/marshmallowPB/setup/InterferenceSquishSetting.png').default}
style={{ width: '80%' }}
/>

#### Squish Animation Strength

Adjusts the strength of the chest squish animation.  
If the chest is large, lower this value to keep it from squishing too much sideways.  
(Equivalent to the Weight of the Scale Constraint on the breast bones.)

#### Side Compression Animation Strength (When Both Breasts Interact)

Adjusts the strength of the side squish animation when both breasts are pressed together.

#### Breast Interference

Sets whether to place interference colliders between the left and right breasts.

#### Interference Collider Size

Sets the size of the colliders used for interference between the left and right breasts.

#### Breast Interference with Other Players

Sets the function that makes the chest interfere with other players’ Marshmallow PB.  
Besides the chest, it can also interfere with the default head collider.  
It can also be turned on and off from the menu.

#### Floor Collider

Sets whether to interfere with the floor collider.  
The chest will squish when lying face down, for example.

---

### Anti-Penetration Setting

<img
src={require('/img/marshmallowPB/setup/AntiPenetrationSetting.png').default}
style={{ width: '80%' }}
/>

#### Position of the Compression Limit Collider

Sets the position of the collider that limits squishing.  
The larger the value, the harder it is to squish.  
The normal squish of the breast bones and the squish from gravity add up, so this collider is placed to prevent clipping.

#### Anti-Penetration System

Enables the anti-penetration system.  
Both breast bones follow each other, preventing clipping caused by only one side moving.  
It can also be turned on and off from the menu.

#### Disable Squish Function

Disables the squish function of Marshmallow PB.  
It can also be turned on and off from the menu.

#### Rotation Function (When Both Breasts Interact)

Enables the rotation function when both breasts interact.  
When both breasts are pressed together, the bones are rotated slightly inward to prevent clipping.

---

### Menu Setting

<img
src={require('/img/marshmallowPB/setup/MenuSetting.png').default}
style={{ width: '80%' }}
/>

#### Generate Menu for MarshmallowPB

Generates the control menu for Marshmallow PB.  
You can turn “Breast Interaction with Other Players”, “Penetration Prevention System”, “Disable Compression Function”, “Switch to Normal PB”, and “Disable PB” on and off.

#### Menu Install Destination (if changing)

Lets you change where the menu is installed.  
If not specified, it is added to the top level.

---

### Advanced Setting

<img
src={require('/img/marshmallowPB/setup/AdvancedSetting.png').default}
style={{ width: '80%' }}
/>

#### Apply preset using chest bone as the base

Applies the preset using the chest bone as the reference.  
Because it uses the position relative to the chest bone, the preset applies correctly even if you change the avatar’s body shape or position in Unity.  
If the bones have been changed significantly in Blender or similar, set it up as an unsupported avatar.

#### Use This Object’s Transform as Offset

Uses the position of marshmallow_PB_Setup as the offset for Marshmallow PB’s position, rotation, and scale.  
If the avatar is moved upward by heels or similar, the position of Marshmallow PB shifts with a normal preset.  
In that case, turn this on and move marshmallow_PB_Setup upward by the same amount.  
In most cases “Apply preset using chest bone as the base” is enough, but if the position is still off, you can adjust it with this function.

#### Delete All Child PBs

Deletes all PBs under the specified breast bones.  
Normally only the PB directly on the breast bones is deleted, but turn this option on if the structure is complex, such as on an unsupported avatar.

#### Apply Squish Function Only (Use Original PB)

Keeps the avatar’s original PB and applies only the squish function of Marshmallow PB.  
In this case, the jiggle function of Marshmallow PB is disabled and the original PB is used as is.  
When using this setting, turn off Allow Grabbing on the original PB.

---

### PB Preset Setting

<img
src={require('/img/marshmallowPB/setup/PBPresetSetting.png').default}
style={{ width: '80%' }}
/>

#### Import

Loads the entered PB code and applies it to the PB settings.  
The PB settings hold the PhysBone, Inertia, and Parallel Bone settings that affect how the chest jiggles. (Angle limits, touch permissions, etc. are excluded.)

#### Export

Converts the current PB settings into a PB code.  
By sharing this code, you can easily share your Marshmallow PB settings.

#### Save

Saves the current PB settings as a PB preset.  
The saved settings are added to the PB Preset list.
