
# Q&A

:::info 页面说明
当 Marshmallow PB 正常工作却仍有不满或疑问时，请参阅本页面。  
（若想了解更进阶的用法，请参阅 [“使用方法 / 应用篇”](https://wataame89.github.io/documents-wataameya/zh/marshmallowPB/howtouse/addition)；若出现异常则请参阅 [“当遇到问题时”](https://wataame89.github.io/documents-wataameya/zh/marshmallowPB/trouble)）
:::

### 完整包（Full Pack）里包含什么

完整包包含 Marshmallow PB 本体以及追加预设 ⓪ 和 ①，无需另外购买追加预设。  
追加预设更新后，请从 BOOTH 的库（Library）中下载最新版。（最新版本可在[「更新日志」](./6_changelog.md)中确认）

### 想了解基本包与追加预设 ⓪・① 的区别

- **基本包（Basic Pack）**：Marshmallow PB 本体，包含基本支持头像的预设。
- **追加预设 ⓪（Additional Preset Vol.0）（免费）**：ver1.0 时已支持的头像等的预设。
- **追加预设 ①（Additional Preset Vol.1）（付费）**：新支持的头像的预设。今后新支持的头像也会追加到这里。

追加预设只包含预设数据，因此需要本体（ver2.0 及以后）才能使用。  
各自支持的头像请参阅[「介绍」](./1_intro.md#支持的头像)。

### 追加预设只导入最新版就可以吗

最新版中已包含以前各版本的全部预设，只需导入最新版即可。  
（例：追加预设 ① 的 v4 中也包含 v1、v2、v3 的预设）

### 支持的头像的预设没有出现在列表中

请确认以下几点。

- 追加预设 ⓪・① 中的头像，需要在本体之外另行导入追加预设。
- 追加预设只能在 ver2.0 及以后的版本中使用。（在 ver1.7.18 及更早版本中不会显示）
- 预设列表较长时，点击下方的箭头可以显示后面的部分。ver2.0.5 及以后，可以在搜索栏中输入头像名称来查找。
- 如果购买的是完整包，请确认是否已从 BOOTH 的库中下载了最新版的追加预设。

如果仍然没有显示，请先删除 marshmallow_PB 文件夹，然后按「最新版本体 → 追加预设」的顺序重新导入。

### 想在不在支持列表中的头像上使用

不在支持列表中的头像，也可以作为未支持头像进行安装。  
请按照[「安装方法」中的「未支持头像的情况」](./2_howtouse/21_install.md#未支持头像的情况)设置胸部骨骼并调整碰撞体的位置。

### 想更新 Marshmallow PB

请先删除 marshmallow_PB 文件夹，再导入最新版。（尤其是从 beta 版更新时）  
如果使用了追加预设，请在导入本体之后重新导入追加预设。  
从 ver1.7 及更早版本迁移时，还需要点击 marshmallow_PB_Setup 中的「参数初始化」。  
※用「Save」保存的 PB 预设如果在 marshmallow_PB 文件夹内，会被一并删除。如有需要，请先用「Export」记下代码。

### 想调整碰撞体的位置或大小

使用预设进行设置时，位置是固定的。  
如需调整，请不选择预设、作为未支持头像进行设置，这样就可以自由更改碰撞体的位置和大小。（另请参阅[「进阶用法」](./2_howtouse/23_addition.md)）

### 与其他玩家接触时胸部剧烈抖动

由于目前的实现方式，与其他玩家的胸部干涉难免会出现一定程度的抖动。  
如果介意，请关闭「与其他玩家的胸部干涉」。（也可以在 VRChat 内的菜单中关闭）

### 想在 VRChat 中更改 Marshmallow PB 的大小

由于 Marshmallow PB 的内部实现方式，无法在 VRChat 内改变其大小。

### 想把它用在臀部

Marshmallow PB 只能引入一个，所以无法同时在胸部和臀部使用。

### 想用上臂压扁 Marshmallow PB

有些头像的预设中，已经设置了头像自带的上臂等碰撞体。  
如果想自行设置，请在上臂添加 PB 碰撞体，并将该碰撞体登记到 Marshmallow PB 的 PhysBone 设置的 Collider 中。

### 胸部拉伸过长

#### 当弯腰时胸部过度下垂：

在设置项目中将「易下垂度」的数值调小，就不会下垂过度。

#### 当抓住拖拽时胸部过度延伸：

通过减小 PhysBone / MaxStretch 值即可应对。

### 想像普通 PB 那样固定住 Marshmallow PB

可以通过设置项目 PhysBone Setting 中的「AllowPosing (允许固定)」进行设置。（默认值为 FALSE）

### 想让 Marshmallow PB 完全停止运作

用动画将头像下生成的「marshmallow_PB」关闭后，就不会再运作。

### 想把已设置的 Marshmallow PB 头像进行贩卖

根据规定，**不允许将其设置在自制头像上之后进行售卖**。（参阅[「使用条款」](./7_licence.md)）

### 想将导入了 Marshmallow PB 的头像还原到最初

#### 使用新方式时：

新方式会以非破坏性的方式引入，因此只要删除头像下的 marshmallow_PB_Setup 即可恢复到导入前状态。

#### 使用旧方式（未用 Modular Avatar）时：

旧方式会对头像和 FX 进行复制，若要还原必须进行操作。Marshmallow PB 会复制同名骨骼（例如 Chest/breast_L/breast_L/…），并将原先的胸部骨骼作为其子。  
所以只需把这两个同名骨骼中的子骨骼提出，然后删除父骨骼即可复原。再删除带有 “marshmallow” 字样的其他对象，并将 FX Layer 切回原始头像。最后把头像名称末尾的 “\_MPB” 删除就完成了。（如果头像或 FX 的名称以 “\_MPB” 结尾，会被引入工具拒绝）  
详情可查看以下视频。

<iframe width="560" height="315" src="https://www.youtube.com/embed/Nh1pLiSWz6I?si=6jGZxrHTBik8gz7L" title="YouTube video player" frameBorder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowFullScreen></iframe>

