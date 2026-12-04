# Pokémon Animation GLB Pose Exporter

**Turn embedded game animations into static 3D meshes for digital sculpting, custom poses, dioramas, and 3D printing workflows.**

![Three.js](https://img.shields.io/badge/Three.js-r180-049EF4) ![GLB](https://img.shields.io/badge/Input-GLB-blue) ![Export](https://img.shields.io/badge/Export-OBJ%20%7C%20GLB-green) ![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20Mobile-orange) ![Processing](https://img.shields.io/badge/Processing-Client--side-success)
<h2>Application Preview</h2>

<p align="center">
  <img src="./Screenshot_20261204_094601_Chrome.jpg"
       alt="Pokémon Animation GLB Pose Exporter"
       width="450">
</p>

<p align="center">
  <i>Previewing the Roar animation and extracting a static pose from an animated GLB model.</i>
</p>

<p align="center">
  <a href="https://leonsc24.github.io/Pokemon-animation-glb-pose-exporter/">
    <b>Launch Web Application</b>
  </a>
</p>
## Overview

Pokémon Animation GLB Pose Exporter is a lightweight, browser-based application designed to bridge the gap between animated video game assets and static 3D modeling and sculpting workflows.

The project was developed primarily for working with Pokémon character models sourced from game-asset archives that distribute extracted models in the glTF Binary (`.glb`) format, such as Nostalgia64. Many such assets contain not only the character's geometry and textures but also its original skeleton, skin weights, and animation clips. These clips may include battle idles, physical attacks, ranged attacks, damage reactions, jumps, roars, transformations, and other character-specific movements. The available animations depend entirely on the imported asset.

Ordinarily, importing one of these models into a sculpting application may expose only its default or rest pose. Even though its animations are stored inside the GLB, a static mesh importer may not evaluate the skeleton or apply the deformations produced by those animations.

This application solves that problem by evaluating an embedded animation at a user-selected time, calculating the resulting position of each mesh vertex, and exporting that evaluated geometry as a new static model. The selected pose becomes part of the mesh itself, instead of remaining dependent on an animation timeline or skeletal rig.

The resulting model can serve as a geometrically posed blockout for resculpting, detailing, remeshing, figure design, or diorama construction in applications such as Nomad Sculpt, ZBrush, and Blender.

Although Pokémon assets are the intended use case, the application is not restricted to any specific game, character, franchise, or generation. It can also process compatible animated GLB files from other sources, including original user-created assets.

## Key features

| Feature | Description |
| --- | --- |
| Local GLB import | Load self-contained binary glTF models directly from device storage. |
| Animation discovery | Enumerate and display the animation clips embedded within the imported asset. |
| Rest pose | Inspect and export the model's unanimated state. |
| Animation playback | Play, pause, and repeatedly preview a selected clip. |
| Timeline scrubbing | Select a pose with a slider configured for 0.001-second increments. |
| Frame stepping | Move backward or forward by 1/30 second for precise pose selection. |
| Interactive 3D viewport | Orbit, pan, zoom, and automatically fit the model into view. |
| Grid and wireframe | Toggle the reference grid and inspect mesh topology. |
| Skeletal pose baking | Convert bone-driven vertex deformation into permanent mesh coordinates. |
| Morph-target baking | Capture supported blend-shape deformation at the selected animation time. |
| Multi-part models | Export visible mesh parts together while retaining their evaluated spatial arrangement. |
| OBJ export | Generate a static, geometry-focused model with UV coordinates and recalculated normals where applicable. |
| GLB export | Generate a static binary glTF model with supported materials and textures where possible. |
| Compression support | Load compatible Draco, Meshopt, and KTX2/Basis Universal assets through Three.js decoders. |
| Descriptive filenames | Include the original model name, selected animation, and pose timestamp in the exported filename. |
| Mobile-friendly interface | Use touch controls on compatible Android devices and other modern browsers. |
| Client-side processing | Import, evaluate, bake, and export files directly in the browser without a dedicated conversion server. |

## Getting started

### Use the hosted application

Open the GitHub Pages website associated with this repository. No installation, command-line tools, account registration within the application, or desktop modeling software is required.

1. Obtain a compatible animated `.glb` model that you are authorized to use.
2. Open the application in a modern WebGL-capable browser, such as Chrome.
3. Choose the model from your device storage.
4. Select an animation from the automatically populated drop-down menu.
5. Play the animation to inspect its movement.
6. Pause playback and use the timeline or frame-step buttons to locate the desired pose.
7. Rotate and inspect the model from multiple angles.
8. Select **Export posed OBJ** or **Export posed GLB**.
9. Open the exported file in your preferred sculpting or modeling application.

For example, exporting a Mega Venusaur model at 1.250 seconds into a clip named `Mega Appeal` may produce a filename similar to:

```text
Mega_Venusaur_Mega_Appeal_1.250s.obj
```

The original input file is not modified by the export process.

### Which export format should I use?

| | OBJ | GLB |
| --- | --- | --- |
| Static posed geometry | Yes | Yes |
| UV coordinates and normals, where available | Yes | Yes |
| Standard materials and embedded textures | No | Attempted, subject to compatibility |
| Skeleton and animation retained | No | No |
| Primary use | Sculpting blockouts and geometry refinement | Colored references and material-aware editing |

For geometry-first workflows in Nomad Sculpt or ZBrush, OBJ is a useful starting point. Use GLB when preserving the original appearance is important, and verify the result in the destination application.

## How it works: the science behind pose baking

### 1. Understanding an animated GLB

GLB is the binary container format for glTF (GL Transmission Format), a standard maintained by the Khronos Group for transmitting 3D scenes and assets. A self-contained GLB can include vertex positions, triangle indices, normals, UVs, materials, texture images, node hierarchies, skeletal joints, skin weights, inverse bind matrices, morph targets, and animation keyframes.

In a rigged model, mesh vertices generally begin in a reference configuration called the **bind pose**. Animation changes the transformations of nodes and joints over time. The renderer uses those transformations to deform the visible surface, but the stored base vertex coordinates do not need to change.

This separation is useful for real-time games: one mesh can perform many movements without storing a complete independent model for every animation frame. However, a sculpting application that only reads static geometry may not reconstruct the pose visible in an animation viewer.

### 2. Evaluating an animation at a specific time

The application uses Three.js `GLTFLoader` to decode the asset and `AnimationMixer` to evaluate the imported animation clips. Selecting a clip creates an animation action. Scrubbing assigns the selected timestamp to that action and calls `mixer.update(0)` to evaluate it without advancing time.

Animation samplers define how values change between keyframes. Depending on the source data, glTF supports stepped values, linear interpolation (including appropriate quaternion interpolation for rotations), and cubic spline interpolation. The engine calculates supported animated node transformations and morph weights at the chosen time, even if that moment falls between stored keyframes.

The application updates the scene's world matrices so the hierarchy reflects the current pose before extracting geometry.

The time slider has a nominal resolution of one millisecond. The frame buttons move in 1/30-second intervals. Neither setting implies that the original game recorded animations at 1,000 or 30 frames per second; the application samples the continuous or stepped animation according to its original interpolation data and the precision available at runtime.

### 3. Linear blend skinning (skeletal deformation)

A skeletal mesh associates vertices with joints using joint indices and weights. A vertex influenced by several joints moves according to a weighted combination of those joints' transformations.

In simplified common-coordinate-space notation, the linear blend skinning equation is:

$$
\mathbf{p}_{\mathrm{posed}}(t) = \sum_{j=1}^{k} w_j \; \mathbf{G}_j(t)\,\mathbf{B}_j^{-1}\,\mathbf{p}_{\mathrm{bind}}
$$

Where:

- $\mathbf{p}_{\mathrm{bind}}$ is the original vertex position, expressed in homogeneous coordinates.
- $w_j$ is the skin weight for the joint influencing that vertex.
- $\mathbf{G}_j(t)$ is the joint's evaluated global transformation at time $t$.
- $\mathbf{B}_j^{-1}$ is the joint's inverse bind matrix, relating the original geometry to the joint's bind-space configuration.
- $k$ is the number of joint influences represented in the calculation.

Weights are normally normalized so their sum is one. The actual Three.js implementation handles the mesh's bind matrices and coordinate-space conversions in addition to this simplified expression.

For example, a vertex with 70% influence from one joint and 30% influence from another follows both joints proportionally, producing a deformation that follows the rig rather than moving rigidly with only one bone.

The exporter does not attempt to reconstruct poses from screenshots, infer skeletal structure using AI, or manually reposition limbs. It evaluates the original rig and animation data already present in the asset.

### 4. Morph targets and shape deformation

Some game assets also use morph targets (often called blend shapes) for facial movements, expressions, or changes in body geometry. For relative morph targets, the basic calculation is:

$$
\mathbf{p}_{\mathrm{morph}} = \mathbf{p}_{\mathrm{base}} + \sum_{i=1}^{n} \alpha_i\,\Delta\mathbf{p}_i
$$

Here, $\alpha_i$ is the current influence of morph target $i$, and $\Delta\mathbf{p}_i$ is its vertex displacement. When both morph targets and skeletal skinning are present, supported morph deformation is evaluated before skinning.

This lets the application capture supported facial and body deformations as geometry rather than relying solely on bone rotations. It does not reconstruct expressions or markings that exist only in custom shaders or texture sequences.

### 5. Baking evaluated vertices into a static mesh

The core of the application is its `bake()` function. For each visible mesh in the loaded model, the application:

1. Clones the mesh's geometry, leaving the imported geometry intact.
2. Iterates through its vertex positions.
3. Calls Three.js `getVertexPosition()` to retrieve each evaluated position, including supported morph and skeletal deformation.
4. Writes those positions into the cloned geometry's position buffer.
5. Removes morph attributes, joint indices, skin weights, and the now-stale tangent attribute.
6. Recalculates vertex normals and bounding volumes.
7. Copies the mesh's evaluated world transform onto a new ordinary `Mesh` object.
8. Adds the resulting mesh and cloned materials to a separate export scene.

The essential vertex extraction is equivalent to the following excerpt from `index.html`:

```javascript
const g = o.geometry.clone();
const pos = g.attributes.position;
const v = new THREE.Vector3();

for (let i = 0; i < pos.count; i++) {
  o.getVertexPosition(i, v);
  pos.setXYZ(i, v.x, v.y, v.z);
}

pos.needsUpdate = true;
g.morphAttributes = {};
g.deleteAttribute('skinIndex');
g.deleteAttribute('skinWeight');
g.deleteAttribute('tangent');
g.computeVertexNormals();
g.computeBoundingBox();
g.computeBoundingSphere();
```

The new geometry stores the selected shape explicitly. The static output no longer needs the original bones or animation curves to reproduce that pose. Existing mesh topology is generally retained; baking is a deformation operation, not a remeshing or subdivision operation.

### 6. Serializing the posed model

The application uses `OBJExporter` for static OBJ output and `GLTFExporter` for binary GLB output. The latter is invoked with `binary: true`, `onlyVisible: true`, and an empty animation list.

Downloads are generated from browser-local `Blob` objects. No dedicated server receives the model for conversion. Exported models may contain multiple independent mesh parts; the application does not automatically weld or boolean-union them.

```mermaid
flowchart TD
    A[Animated GLB] --> B[Decode geometry, materials, rig and clips]
    B --> C[Select animation and timestamp]
    C --> D[Evaluate nodes, joints and morph targets]
    D --> E[Extract deformed vertex positions]
    E --> F[Clone static geometry and recalculate normals]
    F --> G[Build static export scene]
    G --> H[OBJ]
    G --> I[GLB]
    H --> J[Digital sculpting and print preparation]
    I --> J
```

## Applications for Pokémon sculpting and 3D printing

Access to the original animation data can provide many distinct starting poses from a single character model. Instead of manually posing a neutral model, an artist can explore the character's existing movement vocabulary and capture a suitable instant.

Potential applications include:

- Battle-ready figures and dynamic attack poses.
- Evolution-line and multi-character compositions.
- Dioramas inspired by game animations and character interactions.
- Facial-expression and movement studies.
- Resculpting character anatomy from a posed reference mesh.
- Building higher-resolution printable interpretations of low-poly game geometry.
- Comparing different animation samples before committing to a sculpt.

### From posed blockout to printable model

A game model is designed primarily for rendering, not additive manufacturing. An exported pose is therefore a starting point, not a guaranteed print-ready STL or solid.

A typical downstream workflow is:

1. Import the posed mesh into Nomad Sculpt, ZBrush, Blender, or another suitable editor.
2. Inspect disconnected parts, intersecting surfaces, open boundaries, and thin or single-sided geometry.
3. Rebuild or thicken features that rely on texture transparency, such as leaves, petals, or decorative elements.
4. Voxel-remesh, boolean-union, or otherwise reconstruct geometry as needed.
5. Refine anatomical features, sculpt surface detail, and correct deformation artifacts.
6. Check wall thickness, stability, non-manifold edges, and watertightness.
7. Scale to the intended physical size and export a suitable print format, such as STL or 3MF, from the sculpting or modeling application.
8. Verify the result in a slicer before printing.

The pose exporter itself does not perform these print-preparation operations.

## Technical architecture

| Component | Implementation |
| --- | --- |
| Front end | HTML5, CSS, JavaScript ES modules |
| Rendering | Three.js r180 (`0.180.0`), WebGL |
| Navigation | `OrbitControls` |
| Asset loading | `GLTFLoader` |
| Animation evaluation | `AnimationMixer` and `AnimationAction` |
| Geometry extraction | `Mesh.getVertexPosition()` / `SkinnedMesh.getVertexPosition()` |
| Geometry compression | `DRACOLoader` and `MeshoptDecoder` |
| Texture compression | `KTX2Loader` and Basis Universal transcoding |
| Output | `OBJExporter` and `GLTFExporter` |
| File access | Browser File API, ArrayBuffer, Blob, object URLs |
| Hosting | Static web hosting, including GitHub Pages |
| Dependencies | Version-pinned Three.js modules and decoders loaded from jsDelivr |

The current implementation is contained in a single `index.html` file. It does not require a Node.js build process, database, API key, dedicated backend, or paid conversion service.

## Deployment

### GitHub Pages

1. Place `index.html` in the root of this repository.
2. Navigate to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select `main` and `/ (root)`, then save.
5. Use the website URL displayed in the Pages settings once deployment completes.

For a repository named `Pokemon-animation-glb-pose-exporter`, the conventional project-site URL is:

```text
https://YOUR-USERNAME.github.io/Pokemon-animation-glb-pose-exporter/
```

### Local development (optional)

A local HTTP server is useful for development but is unnecessary when using the hosted site. From the directory containing `index.html`:

```bash
python -m http.server 8080 --bind 127.0.0.1
```

Then open `http://127.0.0.1:8080/` in a browser.

## Compatibility and limitations

- Inputs should be self-contained `.glb` files. Proprietary game archives, standalone animation formats, FBX, and loose `.gltf` packages are not directly supported by the current file picker.
- Animation clips must already exist within the GLB; the application does not extract them from original game archives or create missing animations.
- Only one selected animation clip is evaluated at a time; blending clips and manually editing bones are not implemented.
- Original game-specific materials, shader effects, texture swapping, transparency behavior, and other runtime-only effects may differ or be absent.
- The GLB exporter attempts to preserve standard materials and textures, but compressed texture re-export or destination viewer compatibility may cause errors or appearance differences. OBJ is the geometry-focused fallback.
- Recalculating normals can change surface shading relative to the original model. UVs are retained where present, but correct visual appearance is not guaranteed.
- Meshes are not automatically thickened, repaired, subdivided, welded, or made watertight. STL and 3MF export are not implemented in this version.
- Large assets may be constrained by available browser memory, GPU support, or device performance.
- An internet connection is currently needed to obtain external Three.js modules and decoder resources unless they are available in the browser cache. Fully offline operation is not implemented.
- The Mega Venusaur pose export has been demonstrated on Android in the original development workflow. Compatibility across every Pokémon asset, browser, device, or animation type has not been established.

## Privacy

Model loading, animation sampling, geometry baking, and file generation are performed client-side. The application contains no dedicated model-upload endpoint, user account system, or analytics integration. Hosting and CDN providers may receive ordinary web requests when the page and its dependencies are loaded. GitHub Pages hosts the application source rather than the GLB files selected through the application.

## Potential future development

The following are possible enhancements, not current capabilities:

- Direct STL and 3MF export.
- Custom bone manipulation and animation blending.
- Individual mesh selection, isolation, and export.
- Batch extraction of multiple poses from an animation timeline.
- Multi-character scene composition and pose placement.
- Enhanced material inspection and untextured clay preview modes.
- Geometry validation, mesh repair, and print-oriented preparation tools.
- Bundled dependencies and offline-capable Progressive Web App installation.

## Technical references

- [Khronos glTF 2.0 specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)
- [Three.js r180 source](https://github.com/mrdoob/three.js/tree/r180)
- [Three.js AnimationMixer](https://threejs.org/docs/pages/AnimationMixer.html)
- [Three.js Mesh](https://threejs.org/docs/pages/Mesh.html)
- [Three.js SkinnedMesh](https://threejs.org/docs/pages/SkinnedMesh.html)
- [Three.js GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html)
- [Three.js GLTFExporter](https://threejs.org/docs/pages/GLTFExporter.html)
- [Three.js OBJExporter](https://threejs.org/docs/pages/OBJExporter.html)
- [GitHub Pages documentation](https://docs.github.com/en/pages)
- [Nostalgia64](https://www.nostalgia64.com/) — an example of an external game-asset archive; not affiliated with this project.

## Rights, attribution, and licensing

This is an independent, unofficial utility. It is not affiliated with, endorsed by, or sponsored by Nintendo, Game Freak, Creatures Inc., The Pokémon Company, or any game-asset archive.

Pokémon names, characters, designs, and original game assets belong to their respective rights holders. The application does not include, distribute, or extract original game assets from game archives. Users supply their own compatible files and are responsible for ensuring their use, modification, redistribution, and any commercial activity are authorized. Download availability or modification of a model does not itself confer a commercial license.

Three.js is distributed under the MIT license. Refer to its repository and the relevant third-party decoder projects for their license terms. No particular license for this application's own source code is declared by this README; consult the repository's `LICENSE` file if one is added.
