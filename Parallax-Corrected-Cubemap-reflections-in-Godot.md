# Godot Parallax Corrected Cubemap reflections
This short article will showcase Godot’s implementation of cubemap reflections. Godot supports Planar reflections, Screen space reflections, and cubemap reflections. This article will only focus on demonstrating cubemap reflections.  

Cubemap reflections are easy to setup and can be added to a scene by using a reflection probe node. After adding it to the scene, the size must be adjusted so that it covers the area where reflections should appear.
  
The reflection probe captures the environment from this central point. If the central point is covered by an object, it can be moved around by using the handles.
  
Enabling the Box Projection option enables parallax corrected cubemaps. This option gives fairly accurate looking reflections, otherwise, reflections will look misaligned.
![Box reflections](https://i.ibb.co/sQWX6rG/image.png)
  
Several reflection probes can be placed next to each other and they will blend in a nice fashion. Although this is not perfect. Check the [Godot documentation](https://docs.godotengine.org/en/stable/tutorials/3d/reflection_probes.html?) for further reading.
  
For rendering cubemap reflections in an interior, enabling the Interior option stops the probe from capturing the sky.  
![Interior reflections](https://i.ibb.co/1JYwg3V/image.png)

Finally, in the project settings the `Atlas Size` and `Atlas Subdivision` options are found. All of the scene reflections are stored in the reflection Atlas. The Atlas size can be increased to enhance the resolution of the cubemap reflections. Atlas Subdivision determines up to how many reflection probes is allowed in a scene.  
![Godot default reflection atlas settings](https://i.ibb.co/bbc4xKv/image.png)

By default, it is possible to have up to 16 reflection probes in a scene. In order to increase the number of possible reflection probes, the Atlas Subdivision value needs to be increased. Note that increasing the value of atlas subdivisions without increasing the atlas size will lower the resolution of reflections.  