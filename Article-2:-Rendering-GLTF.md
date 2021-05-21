# Rendering GLTF files in on a webpage.

## First and foremost, A WHAT?!

GLTF stands for Graphics Language Transmission Format. Which is a fancy way of saying: A standard file format for three-dimensional scenes and models. They come in two flavours depending on the extension:

- .gltf (JSON/ASCII + external files (option)) 
or 
- .glb (binary + self contained)

The external files in a .gltf could be for instance textures which are being referenced in the .gltf. This would be a good choice if you want to edit later on. A .glb is way faster in loading times as mentioned by the creators at the Khronos institute (3). Therefore I also would recommend .glb files for web rendering.


## Second of all, WHY?!

GTLF files are created by very complex 3D editing software like Blender. Explaining the capabilities of Blender in a short note isn't appreciative enough to its big open source community and creators Still I will give it a try. If you dont understand any of the words below please google it and you will find a lot of information about it:



## Blender Alternatives

I took the time to look up some alternatives to Blender for creating 3D assets. Here are some of the recommended (2). :
1. Autodesk Maya.
2. Natron
3. ZBrush
4. Modo
5. Cinema 4D
6. Rhinoceros
7. SketchUp
8. BforArtist

If you're curious about any of these head to this [site](https://www.educba.com/blender-alternatives/) to learn more.



## References

1. GLTF 2.0. Blender. https://docs.blender.org/manual/en/2.80/addons/io_scene_gltf2.html
2. Blender Alternatives. Priya Pedamkar. Educba. https://www.educba.com/blender-alternatives/
3. Faster Load Times with glTF’s GLB Format. 16-11-2020. Khronos. https://www.khronos.org/news/permalink/faster-load-times-with-gltfs-glb-format