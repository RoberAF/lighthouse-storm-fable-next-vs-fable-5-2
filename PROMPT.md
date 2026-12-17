# Prompt

El mismo prompt exacto se dio a ambos modelos (en inglés, tal cual):

````text
Create an interactive 3D scene in a single HTML file using Three.js (imported as an ES module from a CDN, version r160 or later). Do not use any external assets: all textures, geometry and sounds must be generated in code.

SCENE: "Lighthouse on an island during a night storm"

Mandatory requirements:
1. Ocean: a subdivided plane with a custom ShaderMaterial that simulates waves (sum of at least 4 Gerstner waves), with foam on the crests, fresnel sky reflection, and normals computed in the shader.
2. Rocky island: procedural geometry using noise (simplex or FBM) that you implement yourself, with color varying by height and slope (rock, grass, sand).
3. Lighthouse: modeled from primitives, with red and white stripes. The lantern light rotates and casts a visible volumetric beam (a cone with an additive shader and falloff) plus a real SpotLight that lights up the waves and the island as it sweeps past.
4. Storm: rain with at least 20,000 particles (InstancedMesh or Points with a shader) falling at an angle driven by the wind and disappearing when they hit the water. Random lightning strikes that light up the whole scene for a few frames, with the bolt drawn as a procedural branching line.
5. A small boat floating on the waves: its height, pitch and roll must be computed with the SAME wave function the shader uses (replicated in JavaScript), so it never clips through the water.
6. Sky: a dome with clouds animated by noise in a shader, and exponential fog consistent with the sky color.
7. Post-processing: bloom (UnrealBloomPass) on the lighthouse beam and the lightning, and a final pass with vignette and film grain.
8. Interaction:
   - OrbitControls with sensible limits (the camera cannot go below the water).
   - A lil-gui panel to control: storm intensity (affects wave height, amount of rain and lightning frequency), lighthouse rotation speed, and time of day (from night to dawn, interpolating sky, fog and light colors).
   - Clicking on the water creates a local expanding ripple that also affects the boat.
9. Sound: rain (filtered noise) and thunder synthesized with the Web Audio API, with a delay between the lightning flash and the thunder. Audio only starts after the user's first click.
10. Performance: it must hold 60 FPS on an average laptop. Display an FPS counter. Adjust pixelRatio dynamically if FPS drops below 45.

Code quality:
- Organized into clear sections or classes (Ocean, Island, Lighthouse, Storm, Boat, Audio, UI).
- Short comments explaining the non-trivial parts (especially the wave math).
- Responsive (correct resize handling) with no console errors.

Deliver only the complete HTML file, ready to open in a browser.
````
