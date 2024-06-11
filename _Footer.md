# Performance Comparison of Shader Graphs and HSLS Shaders in Unity

## Introduction
In game development and real-time graphics, shaders are an essential component. They control the rendering of pixels, determining how light interacts with surfaces and creating various visual effects. Shaders can be written differently, commonly through Shader Graphs or High-Level Shading Language (HSLS). This project investigates the performance impact of these two methods.

## Shaders
Shaders are small programs that run on the GPU to control the rendering process in games and other graphics applications. They can be used for a variety of effects, including lighting, shadows, textures, and more complex visual phenomena.

### Where are They Used?
Shaders are ubiquitous in modern graphics engines. They are used in:

* Video games
* Visual effects in movies
* Real-time simulations
* Augmented and virtual reality applications

Multiple Engines Use Blueprints and HSLS
Many graphics engines, including Unity and Unreal Engine, offer tools for creating shaders. These can be high-level, visual tools like Shader Graphs or low-level, code-based tools like HSLS. While blueprints (visual scripting) are widely used for their ease of use and rapid prototyping, HSLS is often preferred for its flexibility and performance.

### Is Using Graphs for Shaders More Expensive Performance-wise?
This project aims to determine whether creating shaders through visual graphs is more performance-intensive compared to writing shaders directly in HSLS. The hypothesis is that while Shader Graphs offer ease of use, they might introduce additional overhead that could affect performance.

## Method
Unity Setup: Two types of shaders were created—one using Shader Graphs and the other using HSLS.
Controlled Environment: All other elements in the Unity project were kept constant to ensure a fair comparison.
Performance Testing: The project involved incrementally loading more shaders until a noticeable drop in frames per second (FPS) was observed. This data was meticulously recorded and saved in an Excel spreadsheet.

## Sources
[HSLS Tutorial](https://www.youtube.com/watch?v=wcGT_jji5xQ)
[Graph Tutorial Part 1](https://www.youtube.com/watch?v=yJrc_ywpTJw&t=579s)
[Graph Tutorial Part 2](https://www.youtube.com/watch?v=FWO4k4-vXXA&t=4s)

## results
<img src="https://github.com/Barth0l0m3w/Advanced_Tools/blob/master/Assets/Assets/fpsPerformance.png" width="600">
<img src="https://github.com/Barth0l0m3w/Advanced_Tools/blob/master/Assets/Assets/GPUTest.png" width="600">

## Analysis
Data Overview: An analysis of the FPS data recorded in Excel, shows how performance degraded with each additional shader.
Comparative Results: the shaders don't have a mentionable difference.
Insights: the hypothesis that the shader made with the graph is invalid. 

