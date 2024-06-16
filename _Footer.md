# Performance Comparison of Shader Graphs and HSLS Shaders in Unity

## Introduction
In this project, I aimed to compare the performance of shaders created using Unity's Shader Graph and High-Level Shading Language (HLSL). Shaders play a critical role in rendering graphics, and optimizing them is essential for maintaining high performance in graphics-intensive applications. By understanding the strengths and limitations of Shader Graph and HLSL, developers can make informed decisions to enhance their workflows.

## Shaders
Shaders are programs that dictate how vertices and pixels are processed to render images on the screen. They are used in various stages of the graphics pipeline to control the visual appearance of objects in 2D and 3D space. Shaders are essential in gaming, simulations, and visual effects to achieve realistic lighting, shading, and textures.

### Where are They Used?
Shaders are essential in modern graphics engines. They are used in:

* Video games
* Visual effects in movies
* Real-time simulations
* Augmented and virtual reality applications

Multiple Engines Use Blueprints and HSLS
Many graphics engines, including Unity and Unreal Engine, offer shader creation tools. These can be high-level, visual tools like Shader Graphs or low-level, code-based tools like HSLS. While blueprints (visual scripting) are widely used for their ease of use and rapid prototyping, HSLS is often preferred for its flexibility and performance.

### Is Using Graphs for Shaders More Expensive Performance-wise?
This project aims to determine whether creating shaders through visual graphs is more performance-intensive than writing shaders directly in HSLS. The hypothesis is that while Shader Graphs offer ease of use, they might introduce additional overhead that could affect performance.

## advantages
### Advantages of Using Shader Graph
1. Ease of Use: Shader Graph provides a node-based interface that simplifies the creation and adjustment of shaders without needing to write complex code. This visual representation helps in quickly understanding and modifying the shader logic, making it accessible to artists and designers​

2. Real-time Feedback: Changes made in Shader Graph are immediately visible in the Unity editor, allowing for rapid prototyping and debugging. This real-time feedback loop can significantly speed up the development process compared to the traditional write-compile-test cycle of HLSL shaders​ 

3. Enhanced Flexibility: The ability to integrate custom HLSL code within Shader Graph using the Custom Function node provides additional flexibility. Developers can create complex shader logic that is reusable across multiple shaders, enhancing both functionality and maintainability​ 

4. Pipeline Integration: Shader Graph is designed to work seamlessly with URP and HDRP, ensuring that shaders are optimized for performance across different hardware configurations. This makes it a versatile tool for developing high-quality graphics for various platforms​ 

### Advantages of HLSL
1. Fine-Grained Control and Optimization: HLSL provides developers with low-level access to the graphics hardware, allowing for fine-tuned optimizations that can be crucial for performance-critical applications. This level of control enables developers to write highly efficient shader code that can make the most of the available GPU resources.

2. Flexibility and Power: HLSL allows for the creation of complex and custom shaders that might be challenging to achieve with node-based tools like Shader Graph. This flexibility is particularly important for advanced rendering techniques and effects that require precise control over the shading process.

3. Extensive Documentation and Community Support: As a well-established language, HLSL has extensive documentation and a large community of developers. This makes it easier to find resources, tutorials, and solutions to common problems, thereby facilitating a smoother development process.

4. Integration with Advanced Rendering Techniques: HLSL is well-suited for implementing advanced rendering techniques, such as physically based rendering (PBR), global illumination, and real-time ray tracing. These techniques often require intricate shader logic that can be more easily expressed and optimized in HLSL.

## Methodology
Unity Setup: Two types of shaders were created—one using Shader Graphs and the other using HSLS.
Controlled Environment: All other elements in the Unity project were kept constant to ensure a fair comparison.
Performance Testing: The project incrementally loaded more shaders until a noticeable drop in frames per second (FPS) was observed. This data was meticulously recorded and saved in an Excel spreadsheet.

## Sources
[Kyle Banks, Unity: Working with Custom HLSL Functions in Shader Graph](https://kylewbanks.com/blog/unity-custom-hlsl-functions-with-shader-graph)
[HSLS Tutorial](https://www.youtube.com/watch?v=wcGT_jji5xQ)
[Graph Tutorial Part 1](https://www.youtube.com/watch?v=yJrc_ywpTJw&t=579s)
[Graph Tutorial Part 2](https://www.youtube.com/watch?v=FWO4k4-vXXA&t=4s)

## Results
<img src="https://github.com/Barth0l0m3w/Advanced_Tools/blob/master/Assets/Assets/fpsPerformance.png" width="550">
<img src="https://github.com/Barth0l0m3w/Advanced_Tools/blob/master/Assets/Assets/GPUTest.png" width="550">

## Analysis
An analysis of the FPS data recorded in Excel, shows;

FPS Performance: Both Shader Graph and HLSL show a similar decline in FPS as the number of shaders increases, indicating comparable performance under load.

GPU Usage: GPU usage increases steadily with the number of shaders for both Shader Graph and HLSL, demonstrating that both methods effectively utilize GPU resources.

## Conclusion
The analysis shows that Shader Graphs and HSLS shaders offer similar performance in terms of FPS and GPU usage. However, Shader Graphs provide several advantages in terms of usability, flexibility, and integration in Unity with advanced rendering pipelines like HDRP and URP. These benefits make Shader Graphs an attractive option for developers and artists looking to create high-quality shaders in Unity without delving into complex shader programming. Though Combining Shader Graph with HLSL through the Custom Function node allows developers to harness the best of both worlds: the ease of visual programming and the flexibility of custom code​.

