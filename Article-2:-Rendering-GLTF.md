# Rendering GLTF files in on a webpage.

This article is meant to inspire web developers to implement 3d assets as a matter of progressive enhancement into their projects. Because it's just to_cool_to_not_do_that. Talk it over with your boss / client / co-worker /  conscience. If he/she like awesome UX, UI and/or Graphics they might also like this stuff.


## First and foremost, A WHAT?!

GLTF stands for Graphics Language Transmission Format. Which is a fancy way of saying: A standard file format for three-dimensional scenes and models. They come in **two flavours depending on the file extension:**

-----------

- **.gltf** (JSON/ASCII + external files (option)) 

-----------

or 

-----------


- **.glb** (binary + self contained)
The external files in a .gltf could be for instance textures which are being referenced in the .gltf. This would be a good choice if you want to edit later on.

-----------

 A .glb is way faster in loading times as mentioned by the creators at the Khronos institute (3). Therefore I also would recommend .glb files for web rendering.

## Second of all, WHY?!

GTLF files are created by very complex 3D editing software like Blender. Explaining the capabilities of Blender in a short note isn't appreciative enough to its big open source community and creators. You can do a LOT in software like these. From sculpting and polygon modeling to adding textures, bones, motion graphics, create any smoke or fluid simulation, you could go realism or pixar-like. Best of all, its free.

So why?! Well, given the capabilities of software like Blender, the quality level of animations on the web could be increased drastically. It all depends on the level of detail the web developer wants to implement in their project. But going from 2d to low-poly (low detail) to high-poly (high detail) can make quite the impact on user experience. 

## HOW?

!Important! If you have never heard about THREE.js check out their documentation on a basic [here](https://threejs.org/docs/#manual/en/introduction/Creating-a-scene)

I forked a project and rendered one of my own sculpted objects into a webpage and was amazed by the result. [View it on Github](https://github.com/stanRepo/floating-shoe). Except of the rendered 3D object all of the credits for that one go to the creator of the tutorial in the README.md (his name is Yuri Artyukh, [Check out his youtube channel](https://www.youtube.com/user/flintyara) ).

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
As long as you export a valid .glb / .gltf  file (with external files) from your program of choice you should be good.



## References

1. GLTF 2.0. Blender. https://docs.blender.org/manual/en/2.80/addons/io_scene_gltf2.html
2. Blender Alternatives. Priya Pedamkar. Educba. https://www.educba.com/blender-alternatives/
3. Faster Load Times with glTF’s GLB Format. 16-11-2020. Khronos. https://www.khronos.org/news/permalink/faster-load-times-with-gltfs-glb-format