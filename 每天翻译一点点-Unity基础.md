**1 Transform **


**2 Gizmos menu**


**3 The Inspector window**









# 1 Transform

file:///C:/Program%20Files/Unity/Hub/Editor/2022.3.62f3c1/Editor/Data/Documentation/en/Manual/class-Transform.html
````
The Transform stores a GameObject’s Position, Rotation, Scale and parenting state. 

存放了位置 旋转 还有 parenting state

Parent 就是这个 GameObject 的父对象。

在 Transform 里，你可以通过：transform.parent 

transform.SetParent(newParentTransform)

来获取或设置父对象。


A GameObject always has a Transform component attached: 

一个gameobject 始终有一个transform 绑定

you can’t remove a Transform or create a GameObject without a Transform component.

没有transform 你不可以移除或者创建一个gameobject

The Transform Component

The Transform component determines the Position, Rotation, and Scale of each GameObject in the scene
.

Every GameObject has a Transform.


Tip: You can change the colors of the Transform axes (and other UI elements)

 (Menu: Unity > Preferences and then select the Colors & keys panel).

【还是读文档好啊 不读文档 我都不知道还有这个呢】

你可以改变颜色 默认的是  x 红 y 青 z 蓝色
 
Properties 和功能

Position | Position of the Transform in the x, y, and z coordinates.
Rotation | Rotation of the Transform around the x-axis, y-axis, and z-axis, measured in degrees.
Scale | Scale of the Transform along the x-axis, y-axis, and z-axis. 

The value “1” is the original size (the size at which you imported the GameObject).


Unity measures the Position, Rotation and Scale values of a Transform relative to the Transform’s parent. 

If the Transform has no parent, Unity measures the properties in world space.

这里说的很明白了 unity度量的 position  rotation  和  scale  都是相对 parent 说的

如果没有parent 的话  则 这个值就是 在世界空间 或者说世界坐标里

Editing Transforms

In 2D space, you can manipulate Transforms on the x-axis or the y-axis only. 

In 3D space, you can manipulate Transforms on the x-axis, y-axis, and z-axis. 

In Unity, these axes are represented by the colors red, green, and blue respectively.

看吧 红 绿 蓝

There are three primary ways you can edit a Transform’s properties:

In the Scene view

In the [Inspector window] 
In your [C# scripts]
三种操作方式
scene 
inspector
C#脚本

Scene view
In the Scene view, you can use the Move, Rotate and Scale tools to modify Transforms. 

These tools are located in the upper left-hand corner of the Unity Editor.

The Hand, Move, Rotate, and Scale tools

You can use the Transform tools on any GameObject in a scene. 

When you select a GameObject, the tool Gizmo
 appears within it. 

The appearance of the Gizmo depends on which tool you select.

[gizmo的形态  transform 的 gizmo的形态 根据你选择的哪个tool （是平移 旋转 还是缩放）来决定]



When you click and drag on one of the three Gizmo axes, the axis’s color changes to yellow. 

【当你点击拖拽 三个gizmo的 axes 之一的时候 axis的颜色会变黄 ps 如果不是读文档 我也还真是没有注意这一点 当然这也说明我的熟练度真的不够】

While you drag the mouse, the GameObject moves, rotates, or scales along the selected axis. 

【当你拖拽鼠标，gameobject 移动 旋转 或者缩放 】

When you release the mouse button, the axis remains selected
松开鼠标 axis 保持着 被选择状态【咳咳咳 我持保留意见】
[]

While moving the GameObject, you can lock movement to a particular plane 
(that is, change two of the axes and keep the third unchanged). 

锁定某一个轴


To activate the lock for each plane, select the three small coloured squares around the center of the Move Gizmo. 

The colors correspond to the axis that locks when you select the square (for example, select the blue square to lock the z-axis).


读明白了英文的意思 但是没有实际明白
因为 好像我选中某一个小方块  square 并没有能做到 锁定某个轴

不过 anyway 不纠结吧 反正也不是太有所谓


Inspector window

Inspector window

In the Inspector
 window, you can use the Transform component to edit the Transform properties of a selected GameObject. 

There are two ways to edit the Transform property values in the component:

Enter values into the property value fields manually. 

直接输入值 手动输入值

This is useful for very specific adjustments.

当你要细调到一个精确值



Click a value field and drag up or down to increase or decrease the value. 
点击一个value field 并且拖动
实际上拖上拖下 和拖做拖右都是可以的


This is useful for less specific adjustments.


C# script
Use the [Transform] API to edit the Transform of a GameObject through script.

通过脚本 使用api 去编辑 transform的..



Grouping GameObjects

In Unity, you can group GameObjects into parent-child hierarchies:
你可以group 一些gameobjects 到一个父子层级里。


A parent GameObject has other GameObjects connected to it that take on its Transform properties.


A child GameObject is connected to another GameObject, and takes on that GameObject’s Transform properties.

 
这里的 “take on” 在 Unity 的上下文里不是指“接管”或者“夺取”，而是更直白的意思：

“继承 / 拥有 / 使用”

具体来说：

Parent GameObject has other GameObjects connected to it that take on its Transform properties.

父物体（Parent）有子物体连接到它，这些子物体会 继承 / 使用父物体的 Transform 属性（位置 Position、旋转 Rotation、缩放 Scale）。

也就是说，如果你移动父物体，子物体的位置会跟着移动；如果父物体旋转，子物体也会旋转；父物体缩放，子物体也会缩放。

A child GameObject is connected to another GameObject, and takes on that GameObject’s Transform properties.

子物体（Child）连接到另一个物体，它会 继承 / 使用那个物体的 Transform 属性。

意思一样，就是子物体的位置、旋转、缩放都会相对父物体发生变化。
 

In the Hierarchy window, child GameObjects appear directly underneath parent GameObjects and are indented in the list. You can select the fold-out icon to hide or reveal a parent GameObject’s child GameObjects.

在Hierarchy 窗口里 ，子物体 处于 父物体 下 
并且 在列表里 缩进了

你可以 通过选中 fold-out icon 去显示和隐藏 一个父物体的所有子物体




A child GameObject moves, rotates, and scales exactly as its parent does. 

Child GameObjects can also have child GameObjects of their own. 

A GameObject can have multiple child GameObjects, but only one parent GameObject.

These multiple levels of parent-child relationships between GameObjects form a Transform hierarchy. 

The GameObject at the top of a hierarchy (that is, the only GameObject in the hierarchy that doesn’t have a parent) is known as the root GameObject.

To create a parent GameObject, drag any GameObject in the Hierarchy window onto another. 

This creates a parent-child relationship between the two GameObjects.

好像没啥好说的

孩子可以有孩子 而且孩子可以有很多孩子 但是只有一个父亲

嗯 和人类一样嘛

制造父子关系 ，就是直接拖上去

Editing Transforms for parent and child GameObjects

You can group GameObjects into parent-child hierarchies.

The Transform values for any child GameObject are displayed relative to the parent GameObject’s Transform values. 

【显示在inspector里的 数值 是相对数值 或者说是 local值】

These values are called local coordinates. 

For scene construction, it is usually sufficient to work with local coordinates for child GameObjects. 

In gameplay, it is often useful to find their global coordinates or their exact position in world space. 

[The scripting API for the Transform component]

(https://docs.unity3d.com/ScriptReference/Transform.html) has separate properties for local and global Position, Rotation and Scale, and lets you convert between local and global coordinates.

transform的 api 对  local 和 global 的 position  rotation  scale 都分别有 各自的 属性对应
并且 让你在 局部 全局的 坐标系里去转化


Tip: When you parent Transforms, it is useful to set the parent’s location to <0,0,0> before you add the child Transform. This means that the local coordinates for the child Transform will be the same as the global coordinates, which makes it easier to ensure the child Transform is in the right position.

【说实话  我不觉得】

Transforms and Scale

The Scale of the Transform determines the difference between the size of a mesh in your modeling application and the size of that mesh in Unity. 

The mesh’s size in Unity (and therefore the Transform’s Scale) is important, especially during physics simulation. By default, the physics engine
 assumes that one unit in world space corresponds to one meter. 

If a GameObject is very large, it can appear to fall in “slow motion”; the simulation is correct because you are watching a very large GameObject fall a great distance.

如果一个 GameObject 非常大，它看起来可能像是在“慢动作”下落；但物理模拟本身是正确的，只是你在看一个非常巨大的物体下落很远的距离。

【这个很好理解 因为实际上下落很快 或者说每秒下落的速度很快 但是如果你的scale 设置的非常大 则会看上去像是慢动作】

Three factors affect the Scale of your GameObject:

The size of your mesh in your 3D modeling application.

The Mesh Scale Factor setting in the GameObject’s Import Settings.

The Scale values of your Transform Component.

Don’t adjust the Scale of your GameObject in the Transform component. If you create your models at real-life scale, you won’t have to change your Transform’s Scale. 

You can also adjust the scale at which your mesh is imported because some optimizations occur based on the import size. 

Do this in the Import settings for your individual mesh. 

Instantiating a GameObject that has an adjusted Scale value can decrease performance.

Note: Changing the Scale affects the position of child Transforms. For example, scaling the parent Transform to (0,0,0) positions all child Transforms at (0,0,0) relative to the parent Transform.




Non-uniform scaling
Non-uniform scaling is when the Scale in a Transform has different values for x, y, and z; for example (2, 4, 2). 

In contrast, uniform scaling has the same value for x, y, and z; for example (3, 3, 3). 

Non-uniform scaling can be useful in a few specific cases but it behaves differently to uniform scaling:

Some components don’t fully support non-uniform scaling. 

For example, some components have a circular or spherical element defined by a Radius property, 

such as Sphere Collider, Capsule Collider, Capsule Collider, Light and Audio Source, Light and Audio Source. 

This means the circular shape remains circular under non-uniform scaling instead of elliptical.

If a child GameObject has a non-uniformly scaled parent GameObject and is rotated relative to that parent GameObject, it might appear skewed or “sheared”. 

There are components that support simple non-uniform scaling but that don’t work correctly when skewed like this. 

For example, a skewed Box Collider does not match the shape of the rendered mesh accurately.

举个例子 一个skewed 的 box collider 和他的 mesh 的形状不可以 精确地匹配 【match】

A child GameObject of a non-uniformly scaled parent GameObject does not have its scale automatically updated when it rotates. 

一个非标准的 【非一致性的】 scaled 的父亲的子物体 不会

As a result, the child GameObject’s shape might appear to change abruptly when you eventually update the scale, 

for example, if the child GameObject is detached from the parent GameObject.


【最后留一点点就不翻译吧 就是一个意思 最好不要在tranform这个组件上去调scale 更加最好不要让他们xyz的尺度不一致】

算了 还是补充一些吧
一、这段话的核心结论（一句话版）

Scale 决定了模型在 Unity 世界中的真实尺寸，这个尺寸会直接影响物理模拟；

正确做法是：在建模阶段和导入阶段把尺寸弄对，而不是在 Transform 里乱缩放。

二 为什么

你在 建模软件（Blender / Maya / Max） 里做的模型，有一个“原始尺寸”

Unity 里显示出来的大小 = 建模尺寸 × 导入缩放 × Transform Scale

👉 所以 Transform.Scale 本质上是在改变“真实世界尺寸”

三、为什么强调物理（Physics）？

The mesh’s size in Unity is important, especially during physics simulation.

By default, the physics engine assumes that one unit in world space corresponds to one meter.


Unity 的物理系统（PhysX）默认假设：
1 Unity Unit = 1 米

如果你：

人物高度 = 1000（相当于 1 公里）

或者石头 = 500 米大
那么：

物体下落看起来像“慢动作”

但重点是👇

❗ 不是物理算错了，是你在看一个超级巨大的物体从超级高的地方掉下来


慢动作那句在说啥？

If a GameObject is very large, it can appear to fall in “slow motion”

意思是：

重力加速度是对的（9.8 m/s²）

但：

你物体 1000 米高

掉 1000 米本来就要很久

所以视觉上像慢动作

👉 这是 尺寸错误带来的错觉

=======================================

影响 Scale 的三大因素

1 建模软件里的尺寸 The size of your mesh in your 3D modeling application.

建模阶段就该是：

人 ≈ 1.7

门 ≈ 2

桌子 ≈ 0.75

2 导入设置里的 Mesh Scale Factor

The Mesh Scale Factor setting in the GameObject’s Import Settings.

FBX / 模型导入时：

比如从 cm → m

或 Blender 的单位换算

这里改，比 Transform 改安全


3 Transform 的 Scale

The Scale values of your Transform Component.

这是最后一层

不推荐频繁使用


Unity 在强烈劝你：别在 Transform 里乱缩放

Don’t adjust the Scale of your GameObject in the Transform component.

为什么？

原因 1：物理 & 精度问题

Collider

Mass

Inertia

Joint

都会受影响

导入阶段可以做优化

some optimizations occur based on the import size

比如：

网格精度

LOD

Physics cooking

👉 Transform.Scale 改不了这些


性能问题（这句很关键）

Instantiating a GameObject that has an adjusted Scale value can decrease performance.

意思是：

如果你：

Instantiate 一个 Scale ≠ (1,1,1) 的物体

Unity 在底层：

可能需要额外矩阵计算

Collider 重新处理

在大量实例化时 → 性能下降

最后那个 Note 在警告什么？

Changing the Scale affects the position of child Transforms.

核心机制

子物体的 Position 是相对于父物体的

Scale 会 乘到子物体的位置上

例子

scaling the parent Transform to (0,0,0)

结果：

子物体的位置 × 0

全部塌缩到 (0,0,0)

👉 不是 bug，是数学必然结果


回头有空再反刍一下





````

# 2 Gizmos menu

