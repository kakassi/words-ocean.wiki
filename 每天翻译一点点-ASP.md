1 什么是asp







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