
# Q&A

:::info Page Description
Please refer to this page if Motchiri Shader is working normally but you have concerns or questions.  
(If you want to learn more advanced usage, check [“How to Use / Advanced”](https://wataame89.github.io/documents-wataameya/en/motchiriShader/howtouse/addition). If it is not working, see [“Troubleshooting”](https://wataame89.github.io/documents-wataameya/en/motchiriShader/trouble))
:::

### Why is there no face mask included?

Face masks are provided only for some avatars.  
For avatars that do not come with one, please create it yourself by referring to [“Creating a Mask” in “Installation”](./2_howtouse/21_install.md#creating-a-mask).

### I want to use it together with PCSS (Real Shadow System)

Due to how the shader works, it is difficult to guarantee compatibility with PCSS, so it is currently not supported.

### I want to use this shader in a Unity game

A separate Motchiri Shader compatible with URP is available.  
Please see [Motchiri Shader URP](https://wataame89.booth.pm/items/7260413).

Example of use: [Mr. Himitsu Shinnyu VR](https://www.dlsite.com/maniax/work/=/product_id/RJ01266526.html/?utm_medium=affiliate&utm_campaign=sns_link&utm_content=RJ01266526&utm_source=mr-vr-jp.github.io%2F)

### I want Poiyomi support

Because it’s impossible to create custom shaders with Poiyomi, there are currently no plans to support it.

### I want to revert my avatar that already has the Motchiri Shader back to its original state

#### In the new method:

Since the new method is a non-destructive installation, removing the motchiri_shader_Setup under the avatar will revert it to the state before installation.

#### In the old method:

If the Motchiri Shader is applied to the avatar, switch the shader to lilToon, delete the motchiri object, and revert the FX layer to its pre-setup state.

