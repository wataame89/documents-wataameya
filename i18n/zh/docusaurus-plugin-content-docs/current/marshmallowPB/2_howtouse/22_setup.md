# 设置面板

---

<!-- ### General Setting -->

<img
src={require('/img/marshmallowPB/setup/Intro.png').default}
style={{ width: '80%' }}
/>

#### Language

设置语言。支持英文、韩文与简体中文。

#### 参数初始化

重置正在设置的参数。（头像预设与乳房骨的设置会保留。）

---

### Basic Setting

<img
src={require('/img/marshmallowPB/setup/BasicSetting.png').default}
style={{ width: '80%' }}
/>

#### 预设

在这里选择头像预设。  
如果预设很多、找不到自己的预设，请点击向下的箭头来显示。  
ver2.0.5 及以后，可以在列表的搜索栏中输入头像名称来筛选。

#### 乳房骨

选择头像的乳房骨。

#### 乳房大小(blendshape)

对于已支持头像，设置**用于增大胸部的形状键**的数值。  
但如果预设名称中写有形状键名称，请设置该形状键的数值。  
如果是未支持的形状键，请按未支持头像的方式进行设置。

#### 乳房骨的Y刻度值(Transform)

仅填写乳房骨的 **Y 缩放值**。（X・Z 不必填写）  
XYZ 的缩放值不相同也没有问题。

---

### PhysBone Setting

<img
src={require('/img/marshmallowPB/setup/PhysBoneSetting.png').default}
style={{ width: '80%' }}
/>

#### PB预设

选择 PB 预设。  
默认预设有「平滑」「抖动」「弹跳」三种类型，每种都可以从三档硬度中选择。  
如后文所述，也可以添加预设。

#### Pull (形状恢复强度)

控制 PB 恢复到原始形状的力度。

#### Momentum (弹簧强度)

控制 PB 的弹簧强度。

#### Stiffness (弯曲刚度/晃动)

控制 PB 不易弯曲（不易抖动）的程度。

#### Gravity (重力强度)

控制 PB 受到的重力强度。  
※设置为大于默认值时，可能会出现异常。

#### GravityFalloff (抗重力的形状保持)

控制 PB 在重力作用下保持形状的程度。  
偏离初始角度后效果会减弱，重力的影响会变强。

#### Immobile (不易移动性)

控制 PB 不易移动的程度。  
对用手按压碰撞体时的动作没有影响。

#### ImmobileType (不易移动类型)

PB 不易移动的类型。  
All motion 时 Immobile 的值作用于所有运动，World 时作用于摇杆移动・跳跃。  
World 模式下普通动作的 Immobile 会被强制设为 0，因此基本上请使用 All motion。

#### LimitAngle (角度限制)

设置 PB 可动角度的上限。

#### LimitRotation (角度偏移)

设置 PB 可动角度的偏移。  
可以按 XYZ 分别设置，并左右对称应用。

#### CollisionRadius (碰撞体大小)

设置碰撞体的大小。

#### AllowCollision (允许触摸)

设置可以触碰 Marshmallow PB 的权限（自己・他人）。

#### StretchMotion (伸缩容易度)

控制 PB 因运动而被压扁、拉伸的容易程度（惯性）。  
值越大，前进后退时胸部因惯性产生的变形越强。

#### MaxStretch (最大伸展)

设置 PB 的最大伸展量。  
值越大，被抓住时胸部可以拉得越长。
设为 0 时，拉伸功能会被禁用。

#### MaxSquish (最大压扁)

设置 PB 的最大压扁量。  
值越大胸部压得越深；值越小压得越浅，衣服也越不容易穿模。  
设为 0 时，压扁功能会被禁用。

#### AllowGrabbing (允许抓取)

设置可以抓取 Marshmallow PB 的权限（自己・他人）。

#### AllowPosing (允许固定)

设置可以固定 Marshmallow PB 的权限（自己・他人）。

#### GrabMovement (抓取行为)

控制被抓住并移动时的跟随程度。  
值越大，越容易跟随手部移动。

#### SnapToHand (抓取时吸附)

设置被抓住时是否吸附到手上。

#### Collider

最多可以设置 10 个与 PB 发生干涉的碰撞体。  
部分预设会自动设置。（例：手臂碰撞体）

---

### Inertia Setting（惯性／伪多重骨骼）

<img
src={require('/img/marshmallowPB/setup/InertiaSetting.png').default}
style={{ width: '80%' }}
/>

#### 启用 Inertia（惯性／伪多骨骼）

启用 Inertia（惯性／伪多骨骼）功能。  
启用后，晃动时除了主骨骼的运动之外，还会追加因惯性而残留晃动的效果。

#### 各项参数

与 PhysBone 相同。  
晃动残留的方式，由惯性／伪多骨骼的 PB 设置相对于主骨骼的 PB 设置决定。  
基本上只需修改 Pull、Momentum、Stiffness、Immobile 即可。

---

### Parallel Bone Setting

<img
src={require('/img/marshmallowPB/setup/ParallelBoneSetting.png').default}
style={{ width: '80%' }}
/>

#### 启用平行骨骼功能

启用平行骨骼功能。  
启用后乳房骨会保持平行，动作更有重量感。

#### 纵向平行度

设置乳房骨纵向的平行度。  
由于纵向与躯干的接触面较大，适合设置为比横向更高的值。

#### 横向平行度

设置乳房骨横向的平行度。

#### 压缩时平行度强化（纵向）

设置胸部被压扁时，纵向平行度强化的程度。  
被压扁的状态下角度变化会受到抑制，平行度更加明显。

#### 压缩时平行度强化（横向）

设置胸部被压扁时，横向平行度强化的程度。

---

### Gravity Setting

<img
src={require('/img/marshmallowPB/setup/GravitySetting.png').default}
style={{ width: '80%' }}
/>

#### 启用重力功能

启用重力功能。  
启用后，乳房骨朝上（仰卧）时会被压扁，朝下时会下垂。

#### 易压扁度

设置乳房骨因重力被压扁的最大值。  
值越大压得越深，设为 0 时不会被压扁。

#### 易下垂度

设置乳房骨因重力下垂的最大值。  
值越大拉得越长，设为 0 时不会下垂。

#### 乳流角度（压扁时）

设置因重力被压扁时，乳房骨向外侧流动的角度。

#### 乳流角度（下垂时）

设置因重力下垂时，乳房骨向内侧靠拢的角度。

---

### Interference / Squish Setting

<img
src={require('/img/marshmallowPB/setup/InterferenceSquishSetting.png').default}
style={{ width: '80%' }}
/>

#### 压扁动画强度

调整胸部压扁动画的强度。  
胸部较大时，如果想防止横向压扁过度，请减小此值。  
（相当于乳房骨 Scale Constraint 的 Weight）

#### 双胸相互干涉时侧向压缩动画强度

调整双胸靠拢时横向压扁动画的强度。

#### 双胸之间的干涉

设置是否在左右胸部之间放置干涉碰撞体。

#### 干涉碰撞体大小

设置左右胸部相互干涉的碰撞体大小。

#### 与其他玩家的胸部干涉

设置与其他玩家的 Marshmallow PB 发生胸部干涉的功能。  
除胸部以外，也可以与头部的默认碰撞体发生干涉。  
也可以从菜单中开关。

#### 地面碰撞体

设置是否与地面碰撞体发生干涉。  
趴下等姿势下胸部会被压扁。

---

### Anti-Penetration Setting

<img
src={require('/img/marshmallowPB/setup/AntiPenetrationSetting.png').default}
style={{ width: '80%' }}
/>

#### 压缩限制碰撞体的位置

设置限制压扁的碰撞体的位置。  
值越大，越不容易被压扁。  
普通的乳房骨压扁与重力造成的压扁会叠加，因此设置此碰撞体用于防止穿模。

#### 穿透防止系统

启用穿透防止系统。  
左右乳房骨会相互跟随，防止只有一侧移动而产生的穿模。  
也可以从菜单中开关。

#### 禁用压扁功能

禁用 Marshmallow PB 的压扁功能。  
也可以从菜单中开关。

#### 双胸相互干涉时的旋转功能

启用双胸相互干涉时的旋转功能。  
双胸靠拢时，骨骼会略微向内侧旋转以防止穿模。

---

### Menu Setting

<img
src={require('/img/marshmallowPB/setup/MenuSetting.png').default}
style={{ width: '80%' }}
/>

#### 生成MarshmallowPB菜单

生成 Marshmallow PB 用的操作菜单。  
可以开关「与其他玩家的胸部交互」「穿透防止系统」「禁用压缩功能」「切换为普通 PB」「禁用 PB」这些功能。

#### 菜单安装位置（如需更改）

可以更改菜单的安装位置。  
未指定时会添加在最上层。

---

### Advanced Setting

<img
src={require('/img/marshmallowPB/setup/AdvancedSetting.png').default}
style={{ width: '80%' }}
/>

#### 以胸部骨骼为基准应用预设

以 Chest 骨骼（胸部骨骼）为基准应用预设。  
由于使用的是与 Chest 骨骼的相对位置，即使在 Unity 中改变头像的体型或位置，也能正常应用。  
如果在 Blender 等工具中对骨骼进行了大幅修改，请按未支持头像进行设置。

#### 使用此对象的 Transform 作为偏移

将 marshmallow_PB_Setup 的位置用作 Marshmallow PB 的位置・旋转・缩放的偏移。  
如果头像因高跟鞋等原因整体向上移动，使用普通预设时 Marshmallow PB 的位置会偏移。  
此时请打开此功能，并将 marshmallow_PB_Setup 向上移动相同的距离。  
多数情况下只用「以胸部骨骼为基准应用预设」就足够了，如果仍有偏移，可以用此功能调整。

#### 删除所有子 PB

删除所设置的乳房骨下的所有 PB。  
通常只会删除乳房骨正下方的 PB，对于未支持头像等结构复杂的情况，请打开此选项。

#### 仅应用压扁功能（使用原始 PB）

保留头像原有的 PB，仅应用 Marshmallow PB 的压扁功能。  
此时 Marshmallow PB 的晃动功能会被禁用，直接使用原有的 PB。  
使用此设置时，请将原有 PB 的 Allow Grabbing 关闭。

---

### PB Preset Setting

<img
src={require('/img/marshmallowPB/setup/PBPresetSetting.png').default}
style={{ width: '80%' }}
/>

#### Import

读取输入的 PB 代码，并应用到 PB 设置中。  
PB 设置中保存影响晃动方式的 PhysBone、Inertia、Parallel Bone 的设置。（角度限制・触摸许可等除外）

#### Export

将当前的 PB 设置转换为 PB 代码。  
分享此代码，就可以轻松分享 Marshmallow PB 的设置。

#### Save

将当前的 PB 设置保存为 PB 预设。  
保存的设置会添加到 PB 预设项目中。
