
# Q&A

:::info Page Description
Refer to this page if Marshmallow PB is functioning normally, but you still have concerns or questions.  
(If you want more advanced usage details, please refer to [“How to Use/Advanced”](https://wataame89.github.io/documents-wataameya/en/marshmallowPB/howtouse/addition). If it isn’t working properly, see [“If You Run into Trouble”](https://wataame89.github.io/documents-wataameya/en/marshmallowPB/trouble).)
:::

### What Is Included in the Full Pack

The Full Pack includes the Marshmallow PB main package and both Additional Presets (⓪ and ①). You do not need to purchase the Additional Presets separately.  
When an Additional Preset is updated, please download the latest version from your BOOTH library. (You can check the latest version in the [“Changelog”](./6_changelog.md).)

### Difference Between the Basic Pack and Additional Presets ⓪ / ①

- **Basic Pack:** The Marshmallow PB main package. It includes the presets for the Basic Support avatars.
- **Additional Preset Vol.0 (⓪) (free):** Presets for the avatars that were supported in ver1.0, and some others.
- **Additional Preset Vol.1 (①) (paid):** Presets for newly supported avatars. Avatars supported in the future will also be added here.

Additional Presets contain preset data only, so the main package (ver2.0 or later) is required to use them.  
For the avatars covered by each one, see [“Introduction”](./1_intro.md#supported-avatars).

### Do I Only Need to Import the Latest Version of an Additional Preset

The latest version also contains all presets from the previous versions, so import only the latest version.  
(Example: v4 of Additional Preset Vol.1 also contains the presets from v1, v2, and v3.)

### The Preset for a Supported Avatar Does Not Appear in the List

Please check the following:

- For avatars in Additional Preset ⓪ / ①, you need to import the Additional Preset in addition to the main package.
- Additional Presets can only be used with ver2.0 or later. (They do not appear in ver1.7.18 or earlier.)
- If the preset list is long, click the arrow at the bottom to see the rest. From ver2.0.5 onward, you can type the avatar name into the search box to find it.
- If you have the Full Pack, make sure you have downloaded the latest Additional Presets from your BOOTH library.

If it still does not appear, delete the marshmallow_PB folder once, then import the latest main package and the Additional Preset again, in that order.

### Using It on an Avatar That Is Not on the Supported List

Avatars that are not on the supported list can still be set up as unsupported avatars.  
Follow [“If Your Avatar Is Not Supported” in “Installation”](./2_howtouse/21_install.md#if-your-avatar-is-not-supported) to set the chest bones and adjust the collider position.

### Updating Marshmallow PB

Delete the marshmallow_PB folder once, then import the latest version. (This is especially important when updating from a beta version.)  
If you use Additional Presets, import them again after the main package.  
When moving from ver1.7 or earlier, you also need to press “Parameter Initialization” in marshmallow_PB_Setup.  
Note: PB presets saved with “Save” inside the marshmallow_PB folder are deleted together with it. If you need them, note down the code with “Export” first.

### Adjusting the Position or Size of the Collider

When you set it up with a preset, the position is fixed.  
If you want to adjust it, set it up without a preset as an unsupported avatar; you can then freely change the position and size of the collider. (See also [“Advanced Usage”](./2_howtouse/23_addition.md).)

### The Chest Shakes Violently When Touching Another Player

Because of how chest interference with other players currently works, some jitter is unavoidable.  
If it bothers you, turn off “Breast Interference with Other Players.” (You can also turn it off from the menu in VRChat.)

### Changing the Size of Marshmallow PB in VRChat

Due to how Marshmallow PB works, it’s not possible to change its size in VRChat.

### Using It on the Butt

Because only one Marshmallow PB can be introduced, you cannot use it on both the chest and butt at the same time.

### Squishing Marshmallow PB with Your Upper Arms

On some avatars, colliders derived from the avatar’s own upper arms may already be set by presets.  
If you want to configure this yourself, add PB colliders to both upper arms and register those colliders in Marshmallow PB’s PhysBone Collider list.

### Chest Stretches Too Much

#### If it stretches too much when bending forward:

Reduce the value of “Sagging Tendency” in the configuration panel so that it doesn’t stretch as much.

#### If it stretches too much when pulled:

You can reduce the PhysBone/MaxStretch value to address this.

### Want to Fix Marshmallow PB in Place Like a Normal PB

You can set this with “AllowPosing (Allow Posing)” under PhysBone Setting in the configuration panel. (The default is FALSE.)

### Stopping Marshmallow PB Completely

Turn off the “marshmallow_PB” object generated under the avatar with an animation, and it will stop working.

### Selling an Avatar with Marshmallow PB Pre-Installed

This is **not permitted** under the usage rules. (See [“License”](./7_licence.md).)

### Reverting an Avatar That Has Marshmallow PB Installed

#### For the new method:

Since the new method introduces it non-destructively, just delete marshmallow_PB_Setup under the avatar to revert to the state before introduction.

#### For the old method:

In the old method, because the avatar and FX are duplicated, returning them to the exact original state requires some work. Marshmallow PB duplicates the same-named bones and nests the existing chest bone under them (e.g., Chest/breast_L/breast_L/…). Therefore, remove the child bone of the two same-named parent-child bones and delete the parent bone to restore it. Then delete all objects named “marshmallow,” revert the FX layer to the original avatar’s FX, and remove “\_MPB” from the end of the avatar name. (If the avatar or FX name ends with \_MPB, it will be rejected by the setup tool.)  
For details, please see the video below.

<iframe width="560" height="315" src="https://www.youtube.com/embed/Nh1pLiSWz6I?si=6jGZxrHTBik8gz7L" title="YouTube video player" frameBorder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowFullScreen></iframe>

