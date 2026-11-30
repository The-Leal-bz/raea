# 3D Animation Quality Audit & Improvement Guide

This document archives all visual, technical, and pipeline issues observed in `claude-city-room-6s.mp4` and provides a concrete blueprint—backed by Three.js and headless rendering best practices—to make future 3D animations look significantly better.

---

## 1. Issues Observed in `claude-city-room-6s.mp4`

### A. Character Geometry & Rigging
- **Disconnected "floating" limbs:** The human character's arms are separate capsules hovering beside the torso with visible gaps—no shoulders, elbows, sleeves, or hands.
- **Primitive "Mr. Potato Head" proportions:** Both characters are assembled from raw, untextured `SphereGeometry`, `CylinderGeometry`, and `BoxGeometry` primitives (e.g., white cube feet on Claude, dot-and-line face on the human).
- **Mesh clipping / Z-fighting:** On Claude's head, a tan ring/visor geometry pokes through the face sphere right above the eyes, creating a harsh intersecting crease.
- **Low-contrast prop placement:** Claude's head propeller sits directly in front of the dark window frame, making it blend into the background and become hard to read.

### B. Poses & Motion
- **Stiff mannequin posture:** The human sits bolt upright staring straight at the camera with both arms held identically in mid-air.
- **Lack of interaction & secondary motion:** Claude stands in a rigid forward-facing pose rather than turning toward the human, shifting weight, blinking, or gesturing naturally.

### C. Lighting, Shadows & Materials
- **Flat, plastic appearance:** Every surface uses smooth, untextured `MeshStandardMaterial` / `MeshPhongMaterial` without roughness variation, normal/bump detail, or environment reflections.
- **Missing real cast shadows:** Only a single fake dark oval sits under Claude. The sofa, coffee table, lamp, and human cast no shadows on the rug or floor, making furniture look slightly floaty.
- **No tone mapping / HDR contrast:** Without ACES Filmic or AgX tone mapping and an environment map, dark areas look muddy and highlights lack depth.

### D. Environment & Set Dressing
- **Bare room surfaces:** The walls are flat purple-grey with no baseboards, wall art, or shelving; the rug is a plain untextured rectangle; the throw pillow is a rigid tilted cube.

---

## 2. How to Make It Look Significantly Better

### 1. Replace Loose Primitives with Rigged GLTF/GLB Models (or Proper Hierarchical Rigs)
- **Best option (Rigged `.glb` + `AnimationMixer`):**
  - Load rigged characters exported as `.glb` (from Blender or [Mixamo](https://threejsresources.com/tool/mixamo)) using `GLTFLoader`.
  - Play and smoothly blend `AnimationClip`s (`idle`, `sitting`, `waving`, `talking`) with `THREE.AnimationMixer` and `action.crossFadeTo(...)` instead of snapping or manually rotating raw cylinders.
  - Use `THREE.Box3` auto-fitting to normalize character height (e.g., `1.8` units) and align feet cleanly to `y = 0` or the sofa cushion top.
- **If building stylized procedural characters in code:**
  - Use a **strict parent-child bone/group hierarchy** (`torso -> shoulderPivot -> upperArm -> elbowPivot -> forearm -> hand`) so limbs never detach from joints.
  - Use `RoundedBoxGeometry`, `LatheGeometry`, and `ExtrudeGeometry` instead of raw boxes/cylinders, and add small geometric clearance (or `polygonOffset`) on hats, hairlines, and visors to prevent face clipping.

### 2. Enable Proper Tone Mapping, Color Space & Environment Lighting
- Configure the `WebGLRenderer` for modern PBR rendering:
  ```js
  renderer.outputColorSpace = THREE.SRGBColorSpace;
  renderer.toneMapping = THREE.ACESFilmicToneMapping; // or THREE.AgXToneMapping / THREE.NeutralToneMapping
  renderer.toneMappingExposure = 1.1;
  ```
- Add an **environment map** (`scene.environment`) using `PMREMGenerator` with `RoomEnvironment` or a low-res HDR equirectangular map at controlled intensity (`scene.environmentIntensity = 0.4–0.7`) so metallic/rough surfaces catch realistic soft reflections without washing out shadows.

### 3. Set Up Real Cast Shadows with Tight Frustums
- Enable soft shadow mapping on the renderer and meshes:
  ```js
  renderer.shadowMap.enabled = true;
  renderer.shadowMap.type = THREE.PCFSoftShadowMap;
  ```
- Set `castShadow = true` and `receiveShadow = true` on characters, sofa, coffee table, lamp, and rug/floor.
- **Tighten the shadow camera frustum** (`light.shadow.camera.left/right/top/bottom/near/far`) to tightly wrap the room rather than the whole skyline, and use `mapSize` of `1024x1024` or `2048x2048` for crisp contact shadows under table legs and feet.
- Add a subtle **rim light** (cool blue from the window behind) to separate dark silhouettes (like Claude's propeller and hair) from the dark window frame.

### 4. Upgrade Materials, Furniture & Room Detail
- Generate lightweight **procedural canvas textures** (wood grain + roughness map for the coffee table/floor, woven fabric bump map for the sofa and rug) so surfaces don't look like flat plastic.
- Replace rigid cubes (like the sofa pillow) with beveled `RoundedBoxGeometry` or subdivided meshes.
- Add simple set-dressing details: baseboards, a framed picture on the wall, curtains/blinds framing the window, and a subtle glow/emissive gradient on the floor lamp shade.

### 5. Deterministic Frame-by-Frame Rendering & Visual QA
- **Never rely on wall-clock `requestAnimationFrame` timing** when recording headless video; step the entire scene deterministically by frame index:
  ```js
  const t = frameIndex / fps;
  mixer.setTime(t); // or deterministic state function draw(frameIndex)
  renderer.render(scene, camera);
  ```
- Capture frames deterministically (e.g., `canvas.toDataURL` / `puppeteer-capture` / HeadlessExperimental CDP) and encode with FFmpeg at high quality (`-r 30 -pix_fmt yuv420p -crf 18`).
- **Visual inspection gate:** Always render and inspect keyframe PNGs (start, 25%, 50%, 75%, end) before final FFmpeg encoding to catch clipping, floating limbs, or bad framing early.

---

## 3. References & Further Reading
- [Realistic Render | Three.js Journey](https://threejs-journey.com/lessons/realistic-render) — Tone mapping (`ACESFilmicToneMapping`), HDR environment maps, and renderer configuration.
- [Tone Mapping Overview — Three.js Forum](https://discourse.threejs.org/t/tone-mapping-overview/75204) — Comparing `ACESFilmic`, `AgX`, and `Khronos PBR Neutral`.
- [Mastering Shadows in Three.js: Setup, Configuration, and Optimization](https://dev.to/outriding/mastering-shadows-in-threejs-setup-configuration-and-optimization-39nn) — Shadow map sizing and tightening directional shadow frustums.
- [Animating 3D GLTF Models in Three.js: AnimationMixer Tutorial](https://www.shanebrumback.com/tutorials/animating-3d-gltf-models.html) — `GLTFLoader`, `AnimationMixer`, cross-fading, and `Box3` auto-fitting.
- [Mixamo — Animation for Three.js](https://threejsresources.com/tool/mixamo) — Free rigged 3D characters and motion-captured animations.
- [puppeteer-capture (Deterministic Frame Capture)](https://github.com/alexey-pelykh/puppeteer-capture) — Frame-perfect, reproducible headless Chrome rendering for FFmpeg.
- [Rendering Videos Frame-by-Frame with Three.js in Headless Chrome](https://dev.to/maham_developer/i-render-videos-frame-by-frame-with-threejs-in-headless-chrome-here-is-why-8j2) — Avoiding dropped frames and timing drift.
