
# 0 其他

Character Effect

https://assetstore.unity.com/packages/vfx/shaders/character-effects-shaders-304307?utm_source=chatgpt.com

Ocean and Lake

https://assetstore.unity.com/packages/vfx/shaders/ocean-lake-shaders-urp-303983




# 1 什么是asp
  AnimeShadingPlus

Anime Shading Plus (ASP) is a specialized toon shader for Unity’s Universal Render Pipeline (URP), 

designed to achieve high-quality JRPG and anime-style character rendering. 

Anime Shading Plus（简称 ASP）是一个专门为 Unity 的通用渲染管线（URP）设计的卡通/二次元风格着色器。


As of early 2026, the documentation is primarily hosted on [GitHub]

(https://github.com/EricHu33/AnimeShadingPlus-Anime-Toon-Shader) 

and within the asset package itself. 

截至 2026 年初，它的主要文档托管在 GitHub 上。同时，部分说明也直接包含在资源包（Asset）本身。

Key Documentation Sections

[Installation Instructions](https://github.com/EricHu33/AnimeShadingPlus-Anime-Toon-Shader/blob/main/Anime%20Shading%20Plus(%2B)%20User%20Manual%20e9875988ae1e41caa5198370d9cc963d/Installation%20Instructions%20and%20Prerequisites%205f0a72aeff00486d9b204b62c99a8035.md): Covers URP setup, Render Pipeline Asset configuration, and required "Collections" package (version 1.5+).



[Render Passes](https://github.com/EricHu33/AnimeShadingPlus-Anime-Toon-Shader/blob/main/Anime%20Shading%20Plus(+)%20User%20Manual%20e9875988ae1e41caa5198370d9cc963d/About%20ASP%E2%80%99s%20Render%20Passes%20dc4c24e96e204d8e826296e185fc0c71.md): 

Details how the shader uses material IDs and custom depth maps for post-processing effects like screen-space outlines.

详细说明该着色器如何利用材质 ID（Material ID）和自定义深度贴图（Custom Depth Maps）

来实现诸如屏幕空间描边（Screen-space Outlines）之类的后处理效果。

[Cel Shading Example](https://github.com/EricHu33/AnimeShadingPlus-Anime-Toon-Shader/blob/main/Anime%20Shading%20Plus(+)%20User%20Manual%20e9875988ae1e41caa5198370d9cc963d/Character%20Rendering%20Example%20-%20Cel%20Shading%20ef046dcd65f148d0a02c54fd35937168.md): 

A step-by-step guide for setting up face shadows, screen-space outlines, and tone mapping. 


Core Features

Shadow Management: Includes a "Depth Offset Shadow" to handle hair-to-face shadowing and tools for baking face threshold maps.

Outlines: Supports both character-only screen-space outlines (with FXAA) and object-space outlines (Inverted Hull method).

Workflow Tools: Provides a "Smooth Normal Bake" tool to fix hard edges on object-space outlines.

Compatibility: Designed for Unity 2022.3.62+ and later, with backported features like screen-space lens flares. 
The asset is available for purchase on the [Unity Asset Store](https://assetstore.unity.com/packages/vfx/shaders/anime-shading-plus-281737).

# 2 ReadMe
````
https://github.com/EricHu33/AnimeShadingPlus-Anime-Toon-Shader/blob/main/README.md

About Anime Shading Plus

Anime Shading Plus (+), or ASP for short, is a Unity plugin specially designed for rendering anime-style characters. 

It helps game developers render 3D characters in the Unity engine with a style close to traditional cel-shading or even more stylized anime character.
帮助游戏开发者 将3d角色 渲染成 近似 传统的赛璐珞风格 或者更加的风格化

This repo serve as a backup for the user manual and also I use github project board as feature roadmap, 

you can check the roadmap and see what features I'm working on or plan to implement.

feature roadmap  
功能路线图

你可以检查路线图 了解我目前正在开发，或者准备开发的功能


Why Anime Shading Plus

Toon shaders are one of the most widely used shader types in Unity, and there are countless discussion and articles about toon shader on the Internet.

However, over the years, I feel that there is no plugin on the Unity Asset Store or Github that meets all of the following conditions at the same time:

动画shader是unity中 最被广泛使用的shader

无数的讨论和文章

但是 在unity asset store 里 没有一个插件可以 meets 入选的所有条件：


Shader dedicated to rendering JRPG, anime-style characters

专为 JRPG / 日系动漫风格角色渲染而设计的 Shader


ShadowMap specially drawn for cel-shaded characters to prevent ugly self shadowing.

为卡通渲染角色定制绘制的 ShadowMap，用于避免难看的自阴影问题

Good inner and outer outline effects (Screen Space Outline and Mesh-based Outline for characters)

高质量的内描边与外描边效果（包括屏幕空间描边和基于网格的角色描边）

Post-processing effects for JRPG, anime-style characters (e.g. Tonemapping)

面向 JRPG / 动漫风格角色的后处理效果（例如色调映射 / Tonemapping）

Special handling of multiple light sources and ambient lighting (indirect light sources) for cel-shaded characters

对多光源与环境光（间接光）进行特殊处理，以适配卡通渲染角色


Option to mix standard PBR and toon shading.


支持标准 PBR 与 Toon Shading 的混合渲染


Additional tools to improve workflow such as face shadow map baking tool and smoothed normal baking tool for mesh-based outline.

提升制作流程的辅助工具，例如用于基于网格描边的面部阴影贴图烘焙工具、平滑法线烘焙工具等



However, I believe that each of these feature is indispensable for achieving high-quality JRPG-like, anime-style character rendering. 

Therefore, I decided to integrate the above functions into a single plugin on the URP pipeline of Unity.

然而，我认为：要实现高质量、接近 JRPG 级别的日系动漫角色渲染，上述每一个功能都是不可或缺的。

因此，我决定将这些功能整合到一个基于 Unity URP 渲染管线的插件中
。
This plugin has the stability/performance/completeness to be a production-ready product for PC platforms. 

At the same time, it can also be used as a based shader to extend upon, for projects that require anime style characters.

该插件在 PC 平台 上具备稳定性、性能与完整性，足以作为可直接投入生产环境的产品使用。

同时，它也可以作为一个基础 Shader 框架，供需要日系动漫风格角色渲染的项目进行二次扩展与定制。

````

[AnimeShadingPlus-Anime-Toon-Shader](https://github.com/EricHu33/AnimeShadingPlus-Anime-Toon-Shader)

需要额外补充的概念 

1 什么叫自阴影 self shadowing.

1️⃣ 正常阴影 vs 自阴影

先区分两个概念：

投射阴影（Cast Shadow）
👉 角色把影子投到地面、墙上
✔️ 一般没问题

自阴影（Self Shadow）
👉 角色自己的 ShadowMap 作用在自己身上
 
````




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

````

Quality Setting

The same project can have different Quality Levels configured with their own corresponding URP assets. 

If you create a URP project directly from the URP category in the Unity Hub, 

there will already be 4-6 different URP assets built-in. 

Often, users find that the shader effect is missing after building the executable, 

turns out the quality of the build target itself uses a different URP asset than the one used in the Editor.

同一个项目可以配置多个 Quality Level（画质等级），每个等级可以对应不同的 URP Asset。

Unity 支持低、中、高、极致等多种画质模式，每种模式可以使用不同的渲染管线设置。

也就是说，低画质模式可以用一个 URP Asset，高画质模式可以用另一个 URP Asset。


如果你直接在 Unity Hub 的 URP 分类下创建项目，Unity 会内置 4 到 6 个不同的 URP Asset。

这些 Asset 分别对应不同的画质等级（比如 Low/Medium/High/Ultra）。

很多用户会发现，打包后的程序里某些 Shader 效果消失，原因是：

打包时使用的 Build Target 的画质等级 指向的 URP Asset 与编辑器里正在使用的 URP Asset 不同。

换句话说，你在 Editor 里看到的效果可能是 High URP Asset，而打包出来的游戏可能用的是 Low URP Asset，所以效果就不一样。


Unity 的 URP 项目可能有多个 URP Asset，每个画质等级可以对应不同的 Asset。

打包前一定要确认 Build Settings → Quality 使用的 URP Asset 和你在编辑器里调试的一致，否则 Shader 特效可能失效。

````



[我们现在看看 我们项目的quality setting 是怎么做的]

````

在 Unity 顶部菜单栏选择：
Edit → Project Settings → Quality

这会打开 Project Settings 面板，直接定位到 Quality 分类。

````

这里需要做一些进一步的说明
````
Graphics Settings 里的 Render Pipeline Asset
菜单位置：Edit → Project Settings → Graphics
作用：这是全局的默认 Render Pipeline Asset，主要在 Editor 里 被使用，或者当 Quality Settings / URP Asset 没有单独设置时 才会生效。

换句话说，它可以看作是 编辑器调试和缺省设置。
 
Quality Settings 里的 URP Asset

每个 Quality Level 可以单独指定 Render Pipeline Asset。

作用：打包（Build）时，Unity 会按照你选择的 Quality Level 来应用对应的 URP Asset。

如果你在 Build 时选择的 Quality Level 对应的 URP Asset 是 None：

URP 相关的特效（如 Shader Graph Shader、URP Renderer Features、Post Processing 等）不会生效。

系统会退回到 内置渲染管线（Built-in RP） 的默认行为，这就是为什么有些 Shader 或效果打包后不显示。
 
总结关系
Graphics Settings → Scriptable Render Pipeline Asset 
         | 默认全局 RP | 编辑器和缺省渲染，如果 Quality Setting 没覆盖

Quality Settings → Render Pipeline Asset 
         | 针对画质等级的 RP | Build 时真正决定使用哪个 URP Asset

打包前一定要检查 Quality Settings → Build Target → Render Pipeline Asset 是否正确，否则 URP 特效丢失。

Graphics Settings 可以当作 Editor 预览用，但不要依赖它控制 Build。
````
====
````
继续扩展

Quality Level 的 Default 与 Platform

在 Edit → Project Settings → Quality 里，你会看到一个 表格：

横向是你的 Quality Levels（Ultra, High, Medium, Low…）

纵向是 平台（Standalone, Android, iOS, WebGL…）

每个平台都可以单独设置 默认勾选的 Quality Level，这个就是 Build / Play 默认用的画质。

所以：

Standalone 默认可能是 High

Android 默认可能是 Medium
这意味着，当你打包时，如果没有指定其他画质，Unity 会用这个默认选中的 Quality Level。
````

打包时能不能指定画质？
````
Unity 编辑器打包：默认是使用 平台对应的 Default Quality Level。

在运行时可以改变画质：

通过 QualitySettings.SetQualityLevel(index, applyExpensiveChanges)
例如：

QualitySettings.SetQualityLevel(3, true); // 切换到第四个画质等级


这样就能在游戏启动后或者运行中动态切换 Quality Level。

打包时本身不指定画质，只是打包了所有 Quality Level 的配置，运行时才选择用哪个。

````


Quality Settings 的勾选（平台列）
````
在 Edit → Project Settings → Quality 表格里，每个平台列（Standalone、Android、iOS 等）上有一个 打勾：

绿色勾（Default）

这是该平台运行时默认选用的 Quality Level。

当你 打包后运行 游戏，如果不手动切换画质，就会使用这个默认勾的画质。

普通勾（可选勾选）

Unity 会把勾选的 Quality Level 的配置包含在 Build 中。

也就是说，打勾意味着在打包时这个 Quality Level 的资源/设置会被带进最终可执行文件。

去掉勾

这个 Quality Level 的配置 不会被包含在 Build 中，也就是说运行时无法切换到这个画质，否则游戏会报错或回退到默认画质。


如果去掉 Default 勾（绿色勾）

该平台没有默认画质了

Unity 打包时仍然会包含勾选的 Quality Level（即使不是默认），但运行时如果不手动切换，游戏可能使用第一个勾选的 Quality Level，或者回退到 Editor 时的当前画质。

简单说：Default 只是运行时启动选择哪一个画质，不影响 Build 是否包含该画质。

 

勾选（✓） → 这个 Quality Level 会被包含在打包文件里，运行时可以切换到它。

绿色勾（Default） → 这个是启动时默认使用的画质，不影响是否打包。

去掉勾 → 不会打包，也无法在运行时切换到它。

去掉 Default 但保留勾 → 打包时仍然包含，可以在运行时手动切换，但启动时不会默认用它。
 

勾选决定是否打包，Default 决定启动时默认使用哪一个画质。
 

````

### 2.4. Add ASP renderer features to the current Universal Renderer Data

2) 通用渲染器数据（Universal Renderer Data）

urp data

URP 资源（URP Asset）会指向一个 Universal Renderer Data 【 在 urp asset 里设置了对应的data】

这个渲染器数据包含了当前渲染管线中各种 渲染通道（Render Passes） 的设置，例如：

前向渲染（Forward Rendering）或延迟渲染（Deferred Rendering）

URP 中的自定义后处理通道（Custom Post Processing Passes）

ASP 插件附带的一些额外 Renderer Features（渲染器功能/特性）也需要在这个渲染器数据中进行配置。

ASP 总共需要 3 个基础的 Renderer Features。请确保在渲染器数据中 添加并启用 这些渲染器功能。

ASP Material Pass 材质渲染通道
ASP ShadowMap 阴影贴图通道
ASP Depth-Offset Shadow 深度偏移阴影通道

The following renderer features included in ASP plugin are optional. 

If you need the corresponding functionality, add and enable them to the current renderer data:

ASP 插件还包含一些可选的 Renderer Features，如果你需要相应功能，也可以添加并启用它们：

ASP ToneMapping - After adding, you can add the Tonemapping effect specially designed for cartoon rendering characters in the camera volume.
ASP Sreen Space Outline - After adding, you can add the screen space outline in ASP to the camera volume.
ASP Mesh Outline - After adding, you can use mesh-based outlines.

ASP ToneMapping：添加后，可在摄像机 Volume 中使用专为卡通风格角色设计的色调映射效果。

ASP Screen Space Outline：添加后，可在摄像机 Volume 中使用屏幕空间轮廓效果。

ASP Mesh Outline：添加后，可使用基于网格的轮廓效果。


我们具体看看吧 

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






`````


About ASP’s Render Passes

https://github.com/EricHu33/AnimeShadingPlus-Anime-Toon-Shader/blob/main/Anime%20Shading%20Plus(+)%20User%20Manual%20e9875988ae1e41caa5198370d9cc963d/About%20ASP%E2%80%99s%20Render%20Passes%20dc4c24e96e204d8e826296e185fc0c71.md#about-asps-render-passes


At the end of the 

[Installation Instructions and Prerequisites]

(https://github.com/EricHu33/AnimeShadingPlus-Anime-Toon-Shader/blob/main/Anime%20Shading%20Plus(%2B)%20User%20Manual%20e9875988ae1e41caa5198370d9cc963d/Installation%20Instructions%20and%20Prerequisites%205f0a72aeff00486d9b204b62c99a8035.md), 

在安装和前提得文档中

it is mentioned that :

提到

There are a total of 3 basic renderer features required by ASP. Please be sure to add and enable the following renderer features in the renderer data: ASP Material Pass, ASP ShadowMap, and ASP Depth-Offset Shadow.

有三种基本的  renderer features 被asp require

分别是
 
ASP Material Pass, 

ASP ShadowMap

ASP Depth-Offset Shadow.

----------------

这 3 个 Renderer Feature 分别对应 3 个相互独立的渲染 Pass。本页将详细说明这些 Pass 的用途。

这 3 个 Renderer Feature 分别对应 3 个相互独立的渲染 Pass。本页将详细说明这些 Pass 的用途。


These 3 renderer features are 3 independent passes. 

This page will explain the purpose of these passes in detail.

这三种渲染特性  是三个独立的passes

本页 将详细解释这三个passes的 目的

---------------

----------------

Material Pass 

材质 pass

Whenever a material of the character renderer uses ASP/Character or ASP/Eye as its target shader, that renderer will be rendered into the Material Pass. 

The Material Pass’s render result is a RGBA32 texture: 

当角色渲染器（Renderer）所使用的材质，其 Shader 为 ASP/Character 或 ASP/Eye 时，该渲染器就会被绘制进 Material Pass。

Material Pass 的输出结果是一张 RGBA32 格式的纹理：




Channel Data Description 

R 

Material ID 

For all ASP material of the character, the ASP Character Panel will assign an independent per-material ID. 

对于角色身上所有使用 ASP 材质的部分，ASP Character 面板会为 每个材质分配一个独立的 ID

G 

Color Luminance 

The color brightness of the renderer's albedo (including albedo map), which is a grayscale of color from 0 to 1. 

渲染器 Albedo（包含贴图）的颜色亮度值，是一个 0~1 的灰度值


B 

Outline Weight 

B channel value of Vertex Color, if set to 0, the outline will be forced to not be displayed. 

顶点色（Vertex Color）的 B 通道；如果该值为 0，则 强制不显示描边

A 

None 

Reserved for self-expansion. 
预留，用于未来扩展

Material ID is very important. 

For example, screen-space outlines and other post-processing effects (such as tone mapping) rely on material IDs to correctly identify pixels belonging to ASP-rendered characters. 

Material ID 非常重要。
例如，屏幕空间描边（Screen-space Outline） 和其他后处理效果（如色调映射 Tone Mapping），都依赖 Material ID 来 准确识别哪些像素属于 ASP 渲染的角色。

【emmmmmm 意思是  .... 逐像素了】

This allows for the application of specific effects to those pixels, or optimizations by skipping pixels that don't require those effects. 

这样做可以：

只对角色像素应用特定的后处理效果

或者对不需要这些效果的像素进行跳过，从而提升性能

此外，Material Pass 还会单独写入一张深度图（Depth Map）。

这是必要的，因为诸如 屏幕空间描边 这类基于屏幕空间的 Shader，需要深度信息来判断：

角色前方是否存在使用 非 ASP 材质 的其他物体

In addition, the Material Pass also writes a separate depth map for the renderer. 

This is necessary because screen space shaders, like screen space outline, need depth information to determine if there are other objects (using non-ASP materials) in front of the character. 


只有这样，才能正确处理遮挡逻辑（Occlusion）。

这也是为什么 屏幕空间描边无法应用于半透明物体 的原因 ——

半透明物体不会写入深度信息，而这些屏幕空间操作又强依赖深度数据。


Only then can they correctly apply the occlusion logic. 

This is also why screen space outline cannot be applied to translucent objects – they simply don't provide the depth data that these operation require. 

===========================================

ASP Shadow Map Pass（ASP 阴影贴图通道）

ASP Shadow Map Pass 

当角色渲染器的材质使用 ASP/Character 或 ASP/Eye Shader 时，这些渲染器所产生的阴影会被写入 ASP Shadow Map。

When a character renderer's material uses the ASP/Character or ASP/Eye Shader, 

the shadows of these renderers will be written into the ASP Shadow Map. 

换句话说：

ASP Shadow Map 是一张“只包含角色阴影”的阴影贴图

不会包含使用其他 Shader 的动态物体或静态物体的阴影


In other words, this is a shadow map that only contains characters, 

and does not contain shadows of dynamic or static objects that use other shaders. 

这部分暂时忽略一下 因为我的大脑无法处理了

Untitled The ASP Shadow Map Renderer Feature provides some parameters for users to customize Parameter Name Description Character Shadow Map Resolution The size of the ASP Shadow Map, with three sizes to choose from: 1024x1048, 2048x2048, and 4096x4096 Clip Distance The farthest rendering distance of the ASP Shadow Map Cascade Count The number of cascade of the Cascade Shadow Map, with support for up to 4 cascades. Shaodw Fade Ratio The fade out level of the ASP Shadow Map, if set to 0 there will be no fade out at all, and when the distance from the camera exceeds the clip distance, you will see the shadow being clipped directly, the recommended setting is 0.5~1


============

我们根据以上信息总结一下

首先

1️⃣ 为什么要单独搞一个 Material Pass？

一句话总结：

ASP 不信任默认的 Camera Color / Depth，它要“自己标记角色像素”

Material Pass 解决了 3 个核心问题：

这是角色吗？
→ 用 Material ID 精确标识

这个部位要不要描边？
→ 用 Vertex Color 的 B 通道控制

角色和场景之间谁在前？
→ 用单独写出的 Depth Map

👉 这比靠 Layer / RenderQueue / Stencil 都要稳定
👉 非常适合 复杂 JRPG / 动漫角色（多材质、多部位）

为什么要material id
2️⃣ Material ID ≠ Object ID（这是很多人会误解的）

ASP 里的 Material ID 是“每个材质”一个 ID：

头发 = 一个 ID

脸 = 一个 ID

衣服 = 一个 ID

这样做的好处是：

不同部位可以 不同描边粗细 / 强度

后处理可以只作用于特定材质

可以做 角色内部的轮廓区分

👉 这是动漫风格里非常重要的一点

3️⃣ 为什么屏幕空间描边一定要深度图？

屏幕空间描边的本质是：

比较“相邻像素的深度差”

如果前方有墙 → 不描边

如果是角色轮廓 → 描边

而 半透明物体不写深度，所以：

你根本不知道“前面有没有东西”

描边就会穿帮

👉 这不是 ASP 的限制，是 屏幕空间算法的物理限制

4️⃣ ASP Shadow Map 是“角色专用阴影”

这是 ASP 非常聪明的一点 👇

普通 URP Shadow Map
→ 所有物体混在一起

ASP Shadow Map
→ 只有角色

好处：

角色阴影风格可以独立控制

不会被场景阴影污染

更符合动漫风格（干净、可控）

5️⃣ 为什么要单独调 Clip Distance / Fade？

因为这是 角色阴影：

太远了看不清 → 没必要算

直接裁剪 → 会“啪”一下消失

Fade → 视觉上自然很多

👉 推荐值 0.5~1 是非常合理的经验值


三、一句话总结 ASP 这套 Pass 的设计哲学

ASP 并不是“一个 Shader”，而是一整套围绕角色渲染构建的“小型渲染管线”。

Material Pass：角色像素标记 & 数据缓存

Shadow Map Pass：角色专属阴影

后处理：基于 Material ID + Depth 的精准控制
==========

是不是还看不懂？

我们继续解释一下

URP 默认 Render Pass 流程（角色 ≈ 场景，一锅端）


【Camera】
   ↓
【Depth Prepass】（可选）
   - 写 Camera Depth Texture
   ↓
【Opaque Pass】
   - 所有不透明物体
   - 场景、角色、道具混在一起
   ↓
【Shadow Map Pass】
   - 所有 Cast Shadow 的物体
   ↓
【Lighting Pass】
   - 主光、附加光、阴影采样
   ↓
【Skybox】
   ↓
【Transparent Pass】
   - 半透明物体（不写深度）
   ↓
【Post Processing】
   - Bloom / ToneMapping / Outline（如果你自己写）
   ↓
【Final Color】

默认 URP 的本质特征

❌ 没有“这是角色”的概念

❌ 没有 per-material 的标记

❌ 后处理只能靠：

Layer

RenderQueue

Stencil（很有限）

👉 URP 是“通用渲染管线”，不是“角色风格管线”


二、ASP 插入后的 URP Render Pass 流程（重点来了）

ASP 不是替换 URP，而是 插入 3 个“角色专用 Pass”。

我用 【ASP】 标出来 👇

🧠 ASP + URP 完整流程（文字流程图）
【Camera】
   ↓
【Depth Prepass】（URP 可选）
   ↓
【ASP Material Pass】 ⭐
   - 只渲染 ASP/Character & ASP/Eye
   - 输出：
       · Material ID (R)
       · Albedo Luminance (G)
       · Outline Weight (B)
   - 同时写入：
       · ASP 专用 Depth Texture
   ↓
【ASP Shadow Map Pass】 ⭐
   - 只渲染角色的阴影
   - 独立分辨率 / Clip / Cascade
   ↓
【URP Opaque Pass】
   - 场景 + 角色正常渲染
   - 使用 ASP Shader 走 Toon 光照
   ↓
【URP Lighting Pass】
   - 主光 / 附加光
   - 阴影：
       · 场景 → URP Shadow Map
       · 角色 → ASP Shadow Map
   ↓
【Skybox】
   ↓
【Transparent Pass】
   - 粒子、特效、半透明
   - ⚠ 不参与 ASP 描边
   ↓
【ASP Screen-Space Effects】 ⭐
   - Screen Space Outline
   - Stylized Tone Mapping
   - 基于：
       · ASP Material Texture
       · ASP Depth Texture
   ↓
【URP Post Processing】
   - Bloom / Color Adjust
   ↓
【Final Color】
三、每个 ASP Pass 在“认知上”到底干了啥？
① ASP Material Pass ——「角色像素登记处」

你可以把它想成：

“先给角色打一张身份证”

这一 Pass 不追求好看，只追求 信息完整：

我是谁？→ Material ID

我亮还是暗？→ Luminance

我要不要描边？→ Vertex Color

我在哪？→ Depth

👉 后处理阶段只需要 查表


② ASP Shadow Map Pass ——「角色专用影子世界」

ASP 直接说：

“角色阴影，我不和场景掺着玩。”

所以你得到：

更干净的阴影

更动漫的阴影边缘

可独立调质量 & 距离

③ ASP Screen Space Effects ——「只对角色下手」

这是 ASP 的杀招：

if (materialID == 0)
    discard; // 不是角色，滚


然后：

只给角色描边

只给角色做风格化 Tone

场景完全不受影响

 
对比点 | URP 默认 | ASP
-- | -- | --
角色识别 | ❌ 没有 | ✅ Material ID
多材质角色 | ❌ 难 | ✅ 天然支持
描边控制 | ❌ 全局 | ✅ 材质级
阴影风格 | ❌ 混在一起 | ✅ 角色独立
后处理性能 | ❌ 全屏 | ✅ 角色区域
动漫风格 | 😐 勉强 | 😍 专业


所以 asp本质上是因为  它都是最终的后处理？
不是类似顶点shader 和 片元shader那样？


五、为什么说 ASP 是“小型角色渲染管线”？

因为它：

有自己的 GBuffer（Material Pass）

有自己的 Shadow Map

有自己的 Screen Space Effect 输入

却 不破坏 URP 原有流程

👉 这是插件级别很难做到的设计


Gbuffer的 G是啥意思


GBuffer 里的 G = Geometry（几何）

所以全名是：

Geometry Buffer（几何缓冲区）

======================


# 3 Setup ASP Character Panel

## 1. Adding the ASP Character Panel to Current Character's Root GameObject

Aside from the renderer feature, the only component in the ASP plugin that needs to be manually configured is the ASP Character Panel. 

Before you start configuring the shader and material, you must first add the ASPCharacterPanel component to the root game object of the character you want to render. 

This component will automatically pass some per-character information required by the shader(such as MaterialID, facing direction..etc) at edit/runtime. 

Without the component the rendering effect will be incorrect.

At the same time, you can also inspect/setup the character’s shadow/mesh outline/surface parameter through ASP Character Panel’s editor UI. 

Which give the developer some QoL improvement over individually inspect/setup each material/renderer of the character.

Usually, the root game object of a humanoid character in Unity is the the one that has the animator. 

After adding the ASP character panel to the root game object of the character, you should see something similar to the following screenshot:




