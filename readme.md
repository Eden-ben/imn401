# 🎮 IMN401 – Infographie et Jeu Vidéo  
### Hiver 2024 · Prof. G. Gilet  
Understanding complexity management and post-processing in real-time graphics.

---

## 📘 Table of Contents
1. [Overview](#overview)
2. [Managing Complexity](#managing-complexity)
   - [Back-Face Culling](#1-back-face-culling)
   - [Frustum Culling](#2-frustum-culling)
   - [Occlusion Culling](#3-occlusion-culling)
   - [Potentially Visible Set (PVS)](#4-potentially-visible-set)
3. [Spatial Acceleration Structures](#spatial-acceleration-structures)
4. [Adding Realism Back](#adding-realism-back)
   - [Transparency](#transparency)
   - [Imposters](#imposters)
5. [Framebuffer & Post-Processing](#framebuffer--post-processing)
   - [Common Effects](#common-effects)
   - [Shadows](#shadows)
6. [Rendering Pipelines](#rendering-pipelines)
   - [Forward Rendering](#forward-rendering)
   - [Deferred Shading](#deferred-shading)
7. [Takeaways](#takeaways)

---

## 🧩 Overview
Real-time rendering must balance **realism** and **performance**.  
The key challenge: *display detailed, realistic scenes with limited computational resources.*

**Objective:**
- Reduce algorithmic complexity.
- Precompute or simulate certain visual phenomena.
- Use visual tricks (“Smoke and Mirrors”) to maintain speed without losing realism.

---

## ⚙️ Managing Complexity

### 1. Back-Face Culling
- Removes faces that face away from the camera.  
- Efficient GPU-based elimination (`glEnable(GL_CULL_FACE)`).
- Reduces up to **50% of primitives** early in the pipeline.

### 2. Frustum Culling
- Eliminates objects outside the camera view volume.
- Based on plane equations — typically done on **CPU or GPU**.
- Avoids unnecessary pipeline processing.

### 3. Occlusion Culling
- Detects if an object is hidden behind others.
- Can use occlusion queries, z-maps, or occluders.
- Often scene-dependent; prevents non-visible objects from being processed.

### 4. Potentially Visible Set
- Precomputes visibility across space subdivisions.
- Builds adjacency graphs of visible cells.
- Used to quickly decide visibility during gameplay.

---

## 🧱 Spatial Acceleration Structures
Optimize scene traversal and reduce rendering load by grouping primitives.

| Structure | Description | Use |
|------------|--------------|-----|
| **BVH (Bounding Volume Hierarchy)** | Tree of bounding boxes | Used in RTX for ray traversal |
| **QuadTree / Octree** | Regular subdivision (2D/3D) | Culling or LOD management |
| **BSP Tree** | Binary space partitioning | Early 3D engines (*Doom*, *Quake*) |

---

## ✨ Adding Realism Back

Once geometric complexity is reduced, reintroduce realism visually through shading and effects.

**Common Techniques:**
- Ambient occlusion (SSAO)
- Environment maps, subsurface scattering
- Shadows and volumetric lighting
- Dynamic weather (rain, snow, sparks, dust)
- Cinematic post effects (Bloom, HDR, Lens Flare)

### Transparency
- Controlled via **alpha channel**:  
  - `1` = opaque, `0` = transparent  
- **Alpha Testing:** discard fully transparent fragments.  
- **Alpha Blending:** mix colors based on transparency.  
- Render transparent objects **after opaque ones** due to sorting issues.

### Imposters
- Replaces complex models with textured quads (billboards).  
- Lightweight and efficient for vegetation, particles, or crowds.  
- Modern usage: dynamic imposters + fragment shaders (e.g., *Diablo III*).

---

## 🖥️ Framebuffer & Post-Processing

### Concept
Render to an off-screen **Framebuffer Object (FBO)**, treat it as a texture, and run a **fragment shader** for full-screen effects.

