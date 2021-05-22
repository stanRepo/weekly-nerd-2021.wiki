# The Best way to render GLTF Objects to the Browser is in React.

This article is meant to inspire web developers to implement 3d assets into their projects. 

Because it's just to_cool_to_not_do_that 😎. 

Just check out any of these sites:
- [Lion](https://www.tecatepalnorte.com/en)
- [Museum of Annoying Experiences](https://annoyingmuseum.zendesk.com/)
- [Battle Damaged Sci-fi Helmet - PBR](https://sketchfab.com/3d-models/battle-damaged-sci-fi-helmet-pbr-b81008d513954189a063ff901f7abfe4)

### Contents of this article:

1. What is a GLTF Object?
2. Why should u use this in your web projects?
3. How to render GLTF Objects in the browser with react.
4. What next?

Difficulty level: ⭐ ⭐ ⭐ ★ ★

## 1. What is a GLTF Object?

GLTF stands for Graphics Language Transmission Format. Which is a fancy way of saying: A standard file format for three-dimensional scenes and models. They come in **two flavours depending on the file extension:**


- **.gltf** (JSON/ASCII + external files (optional)) 


or 


- **.glb** (binary + self contained)
The external files in a .gltf could be for instance textures which are being referenced in the .gltf. This would be a good choice if you want to edit later on.

-----------

 A .glb is way faster in loading times as mentioned by the creators at the Khronos institute (3). Therefore I also recommend .glb files for web rendering.

## 2. Why should u use this in your web projects?

Because it's cool 😎. **And...**

because GTLF files are created by 3D editing software like Blender. Explaining the capabilities of Blender in a short note isn't appreciative enough to it's big open source community and contributors. You can do a LOT in Blender and software alike. From sculpting and polygon modeling to adding textures, bones, motion graphics, create any smoke or fluid simulation, you could go realism or pixar-like. The quality level can be AAA even if you know only some of these concepts. Best of all, it's FREE of charge. 

**So why?! **
Well, given the capabilities of software like Blender, the quality level of graphics on the web could be increased drastically. It all depends on the level of detail the web developer wants to implement in their project. But going from 2d to low-poly (low detail) to high-poly (high detail) can make quite an impact on the User Experience. It makes your website more fun to use. Thus changing it's reflection on the products shown on your website. 

There's lots of ways you could implement these 3D objects but I leave that to your imagination. Feeling uninspired? Take a look at [award winning designs](https://www.awwwards.com/websites/three-js/)

## 3. How to render GLTF Objects in the browser with react.

After you created a .glb file in your software of choice or downloaded (please always credit the author) one from the internet you are ready to render it to the web.

!Important! If you have never heard about THREE.js check out their documentation on a basic 3D scenery in the web[here] (https://threejs.org/docs/#manual/en/introduction/Creating-a-scene).

When you know what a three js scene looks like take a look at this repository on [Github](https://github.com/drcmda/floating-shoe)


I forked a project and rendered one of my own sculpted objects into a webpage and was amazed by the result. All of the credits for that code go to the creator of the repository Yuri Artyukh. His tutorial in the README.md. 
[I recommend checking out his youtube channel](https://www.youtube.com/user/flintyara). He has a lot of cool 3D web related tutorials.

In this repository he build a basic react app that renders a .glb file to the browser. He also added a rotation animation and a user interaction with the 3D object 😯. This tutorial of his uses [React-three-fibre](https://github.com/pmndrs/react-three-fiber) which I now, also recommend. React-three-Fibre is a React renderer for THREE.js. Yes, it is another abstraction to the code but... my experiences with THREE.js made it so that using this well maintained library keeps your code free of "depricated functions". It's a good step in point for this level of 3D results. 

He also uses [Drei](https://github.com/pmndrs/drei). This is " a growing collection of useful helpers and abstractions for react-three-fiber" (4).

Lets take a look at the App.js file of this repository.



React-three-fibre's syntax uses a [JSX](https://www.w3schools.com/react/react_jsx.asp#:~:text=JSX%20stands%20for%20JavaScript%20XML,and%20add%20HTML%20in%20React.).

In the repository above the JSX is implemented as follows:

```
  <>
      <Canvas concurrent pixelRatio={[1, 1.5]} camera={{ position: [0, 0, 2.75] }}>
        <spotLight intensity={0.3} angle={0.05} penumbra={1} position={[5, 25,0]} />
        <Suspense fallback={null}>
          <Shoe />
          <Environment files="royal_esplanade_1k.hdr" />
          <ContactShadows rotation-x={Math.PI / 2} position={[0, -0.8, 0]} opacity={0.25} width={10} height={10} blur={2} far={1} />
        </Suspense>
        <OrbitControls minPolarAngle={Math.PI / 2} maxPolarAngle={Math.PI / 2} enableZoom={false} enablePan={false} />
      </Canvas>
      <Picker />
    </>

```

Which sits in a function like this:

```
export default function App() {
  return (
    <>
      <Canvas concurrent pixelRatio={[1, 1.5]} camera={{ position: [0, 0, 2.75] }}>
        <spotLight intensity={0.3} angle={0.05} penumbra={1} position={[5, 25,0]} />
        <Suspense fallback={null}>
          <Shoe />
          <Environment files="royal_esplanade_1k.hdr" />
          <ContactShadows rotation-x={Math.PI / 2} position={[0, -0.8, 0]} opacity={0.25} width={10} height={10} blur={2} far={1} />
        </Suspense>
        <OrbitControls minPolarAngle={Math.PI / 2} maxPolarAngle={Math.PI / 2} enableZoom={false} enablePan={false} />
      </Canvas>
      <Picker />
    </>
  )
}

```

So the structure looks something like this:
Canvas > Lights, 3D Objects, Environment files (HDRI), Shadows, OrbitControls (make the user move around with controls)
This is the most declarative way of writing 3D assets to the web in my opinion. 


Cool but, this code doesn't run on its own. So the file includes more functions. 

### Reaching to individual objects in a GLTF / GLB file.

Yuri had divided his Shoe Object in different parts. He added a state to his React app on line 8 to register the colors of the individual items in the following way:

```
const state = proxy({
  current: null,
  items: {
    laces: "#ffffff",
    mesh: "#ffffff",
    caps: "#ffffff",
    inner: "#ffffff",
    sole: "#ffffff",
    stripes: "#ffffff",
    band: "#ffffff",
    patch: "#ffffff",
  },
})
```

Then he references to these in the following part on line 48.

```
  // Using the GLTFJSX output here to wire in app-state and hook up events
  return (
 <group
      ref={ref}
      dispose={null}
      onPointerOver={(e) => (e.stopPropagation(), set(e.object.material.name))}
      onPointerOut={(e) => e.intersections.length === 0 && set(null)}
      onPointerMissed={() => (state.current = null)}
      onPointerDown={(e) => (e.stopPropagation(), (state.current = e.object.material.name))}>
      <mesh geometry={nodes.shoe.geometry} material={materials.laces} material-color={snap.items.laces} />
      <mesh geometry={nodes.shoe_1.geometry} material={materials.mesh} material-color={snap.items.mesh} />
      <mesh geometry={nodes.shoe_2.geometry} material={materials.caps} material-color={snap.items.caps} />
      <mesh geometry={nodes.shoe_3.geometry} material={materials.inner} material-color={snap.items.inner} />
      <mesh geometry={nodes.shoe_4.geometry} material={materials.sole} material-color={snap.items.sole} />
      <mesh geometry={nodes.shoe_5.geometry} material={materials.stripes} material-color={snap.items.stripes} />
      <mesh geometry={nodes.shoe_6.geometry} material={materials.band} material-color={snap.items.band} />
      <mesh geometry={nodes.shoe_7.geometry} material={materials.patch} material-color={snap.items.patch} />
    </group>
  )
}
```

What is important to note is the use of the **nodes** and **materials**  objects. These are declared by the importation of the 3D .glb Object on line 29:

```
  // nodes is a named collection of meshes, materials a named collection of materials
  const { nodes, materials } = useGLTF("shoe-draco.glb")

```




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

## WHAT NEXT?


Talk it over with your boss / client / co-worker /  conscience. If he/she like awesome UX, UI and/or Graphics they might also like this stuff.


## References

1. GLTF 2.0. Blender. https://docs.blender.org/manual/en/2.80/addons/io_scene_gltf2.html
2. Blender Alternatives. Priya Pedamkar. Educba. https://www.educba.com/blender-alternatives/
3. Faster Load Times with glTF’s GLB Format. 16-11-2020. Khronos. https://www.khronos.org/news/permalink/faster-load-times-with-gltfs-glb-format
4. Drei. https://github.com/pmndrs/drei.