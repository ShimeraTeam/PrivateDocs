# Post-EIP Roadmap

Following is a tree that show the priorities of group of features we want to add after the end of the EIP, it does not show individual feature priorities:

```
├── Start Metal integration
│
├── More Post-processing effects: SSAO (Screen-Space Ambient Occlusion),
│      Anti-aliasing (FXAA, TAA, SMAA), Auto exposure, Lens flare, Posterize effect,
│      Screen shake, Kuwahara filter...
│
├── Core rendering utilities: Shadow mapping (for libraries that does not have it), Unlit
│      shader…
│
├── Start integrations of new libraries: bgfx and others (not yet decided which ones)
│
├── Surface and more material effects: Standard PBR shader (including parallax
│      occlusion mapping, normal mapping and more…), Cel shading, Dissolve effect,
│      Triplanar mapping (surface blending)...
│
├── Start Vulkan integration
│
├── Particle system (with extensive settings): Additive / alpha-blended particle shaders
│
├── Lighting system: global illumination
│
└── Environmental effects: Skybox and procedural sky, Volumetric clouds (+ included in
       atmospheric scattering), Volumetric fog...
```
