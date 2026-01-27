# 1 什么是asp
  AnimeShadingPlus

[AnimeShadingPlus-Anime-Toon-Shader](https://github.com/EricHu33/AnimeShadingPlus-Anime-Toon-Shader)

# 2 Installation Instructions and Prerequisites

## 2.1  Installation Steps Summary:

````
2.2.1 Verify Unity Editor Version Compatibility: 
     
      Ensure you are using a version of the Unity Editor that is compatible with Anime Shading Plus.
   
     确保版本兼容性   

2.2.2 Install Universal Render Pipeline (URP): 
      Use either the Package Manager or the Unity Hub to install URP into your current project.
      urp 安装
      无论是通过包管理器 还是通过 unity hub 把 URP给安装上

2.2.3  Import Anime Shading Plus Plugin: 
       Import the Anime Shading Plus plugin into your current project.
       emmm 目前我是直接导入的package

2.2.4 Configure Graphics Settings: 
       In the Graphics settings, make sure that the currently selected Render Pipeline Asset is the one provided within Anime Shading Plus Or you can manually add the required Renderer Features(see section 4 ) to the Universal Renderer Data asset currently used by your project.
        emmmm


2.2.5 Verify Quality Settings: 
      Ensure that the Render Pipeline Asset specified in the Quality settings on all quality level are the same asset in the previous step.


2.2.6 Test Demo Scene: 
         Open the demo scene and verify that everything displays correctly, including post -processing effects such as outlines. 

        (Note: The demo scene requires importing Text Mesh Pro.)

2.2.7 
Install Collections Package: Using the Package Manager, install version 1.5.1 or higher of the com.unity.collections package.
💡 The following section of this page explain the detail info about each steps.



````



## 2.2 Configure URP Asset for ASP(Anime Shading +)

配置urp asset

这里其实具体有很多东西 

我这里不能完全展开 稍微留一点 之后再细看
````
Depth Texture（深度纹理）

主要存储 每个像素到摄像机的距离。

必须开启的情况：

SSAO（屏幕空间环境光遮蔽）

轮廓描边（基于深度的描边）

景深（Depth of Field）

屏幕空间阴影/投影

原因：这些特效都需要知道物体前后关系或者深度信息，Shader 才能判断光照遮挡或者边缘位置。

==========


Opaque Texture（不透明纹理）

存储当前 Camera 渲染的 所有不透明物体颜色。

必须开启的情况：

模糊（如屏幕模糊、Motion Blur）

基于场景颜色的边缘描边（color-based outline）

后期透明材质效果（玻璃/半透明采样背景）

原因：这些效果需要采样已经渲染好的像素颜色，如果没有 Opaque Texture，Shader 就拿不到场景颜色信息。

=========================
Depth Texture 和 Opaque Texture 都是额外生成的渲染目标（Render Target），会增加 GPU 内存和性能消耗。

如果只做一些简单 Shader 或者物体渲染，不一定要开启。

一般做 2D 卡通、非屏幕空间后处理 的情况可以不开。


====

需要基于深度的特效 → 开 Depth Texture；需要采样已经渲染颜色的特效 → 开 Opaque Texture。

````


## 2.3 Quality Level and URP Asset (Universal Renderpipeline Asset)




3 

````
https://github.com/EricHu33/AnimeShadingPlus-Anime-Toon-Shader/blob/main/Anime%20Shading%20Plus(%2B)%20User%20Manual%20e9875988ae1e41caa5198370d9cc963d/Setup%20ASP%20Character%20Panel%200c922c2343194cebb63e8c9fdf49abd1.md

### 1. Adding the ASP Character Panel to Current Character's Root GameObject

Aside from the renderer feature, the only component in the ASP plugin that needs to be manually configured is the ASP Character Panel. 
需要手动调节的 只有 asp character 面板 这个组件


Before you start configuring the shader and material, you must first add the ASPCharacterPanel component to the root game object of the character you want to render. 
在你开始配置shader和材质之前 你需要首先add ASPCharacterPanel  component   到 gameobject的根节点



This component will automatically pass some per-character information required by the shader(such as MaterialID, facing direction..etc) at edit/runtime.
这个组件会自动传递一些shader需要的信息
比如 MaterialID、 朝向 等等

在编辑期间 或者 runtime


 Without the component the rendering effect will be incorrect. 

否则 渲染效果不会正确

At the same time, you can also inspect/setup the character’s shadow/mesh outline/surface parameter through ASP Character Panel’s editor UI. 

同时，你还可以通过这个面板 来检查和设置 角色的 shadow 和mesh  outline surface的参数


Which give the developer some QoL improvement over individually inspect/setup each material/renderer of the character. 

在游戏和软件开发里，QoL 是 Quality of Life 的缩写，意思是“生活质量”或者“体验舒适度”，引申到软件开发里就是 提高用户或开发者的使用体验，让操作更方便、更高效。

这个给了开发者一些更好的体验  相比 单独的检查  设置 每一个 material 或者 renderer

Usually, the root game object of a humanoid character in Unity is the the one that has the animator. 

通常。一个人形角色的root 会有一个animator

After adding the ASP character panel to the root game object of the character, you should see something similar to the following screenshot:

所以你会看到

### 2. Confirming the Character's Facing Direction


💡 Please note that after opening the gizmo, you will see a light blue arrow. 

This is the Forward direction of the character as determined by the ASP Character Panel. 

Please make sure that the forward direction of the character object is facing the same direction as the arrow. 

Otherwise, the effect in the shader will be incorrect.

确定朝向

注意那个蓝色小箭头

需要和人脸的方向一致 我们在后面应该可以看到这个设置的意义

`````