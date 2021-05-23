# Introduction
**Core Engine** is a complex system and this section will help you to get a grasp on its inner structure.  

## Configuring Core Engine
As you've already seen in **[Quick Start](https://github.com/lectroMathew/Core/wiki/Quick-Start-guide)** guide, you start by creating `core::CoreConfig` object in your project.  


### Q: Why bother?
 A: **Core Engine** is a highly flexible platform and might be configured differently to achieve different goals. By manually specifying parts you wish to use in it you get full freedom of what you want to do with it afterwards.  

<br>

Unlike Unity and Unreal engines, which only give you some degree of freedom by adding some functionality to the heavy engines themself, you can control **Core Engine** build entirely. It's up to the point where you don't have to include any of the standard modules to the build.

### Q: Why wouldn't I want to include them? Are they bad?  
 A: If you would try to serve every goal at the same time you risk to end up huge and bloated, like the aforementioned and many other engines and tools. Thus, if any of the standard modules don't fit your project, you might want to extend or rewrite them completely, and use your own version. With **Core Engine** this process would be a breeze.

<br>

`core::CoreConfig`


