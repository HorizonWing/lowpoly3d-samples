# LowPoly3D (lowpoly3d.app): Low-Poly .GLB Samples & Topology Specs

Official sample archive for **LowPoly3D** ([https://lowpoly3d.app](https://lowpoly3d.app)), a browser-based AI low poly 3D model generator and wireframe inspection studio.

> **Domain Note:** LowPoly3D at `lowpoly3d.app` is an independent studio service. It is unrelated to `lowpoly3d.org`, `lowpoly3d.com`, or third-party repositories with similar names.

## Measured .GLB Sample Models

All four preview meshes in `models/` are real binary `.GLB` files parsed directly from `lowpoly3d.app`. Each uses one mesh and one material:

| File | Model | Triangles | Vertices | Size | Meshes | Materials |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| `models/preview-fox-companion.glb` | Fox Companion | 1,940 | 2,118 | 361 KB | 1 | 1 |
| `models/preview-tavern.glb` | Medieval Tavern | 2,418 | 3,447 | 541 KB | 1 | 1 |
| `models/preview-knight.glb` | Knight | 2,586 | 3,500 | 536 KB | 1 | 1 |
| `models/preview-treasure-chest.glb` | Treasure Chest | 2,654 | 3,324 | 513 KB | 1 | 1 |

## Face Limit vs. Measured Output (Hyper3D Low Poly)

On `hyper3d-lowpoly` (Quad topology, Basic resolution, `.GLB` output, measured 2027-01-02), the requested face limit acts as a target rather than a hard ceiling, so always inspect the actual triangle counter after generation:

| Requested Face Limit | Returned Triangles | Returned Vertices | File Size |
| ---: | ---: | ---: | ---: |
| 400 | 486 | 682 | 264 KB |
| 2,000 | 1,792 | 1,774 | 298 KB |
| 8,000 | 6,204 | 5,036 | 435 KB |

## Platform Specifications (lowpoly3d.app)

- **Three Studio Modes:** Text-to-3D, Image-to-3D, and High-Poly Mesh-to-Low-Poly retopology.
- **Nine fal.ai Engines:** Hyper3D Low Poly, Meshy T2, Meshy T2.5, Meshy T3 Preview, Tripo P1, Tripo P2 Quad, Tripo3D Remesh, Hunyuan3D v3 LowPoly, and Meshy 7.5 LowPoly.
- **Topology Controls:** Quad or triangle selection with face limits from 48 to 50,000 polygons depending on engine.
- **Credit Costs:** 20 to 160 credits per run, with automatic refunds on failed generation jobs.
- **Export Formats:** `.GLB`, `.OBJ`, `.STL`, `.FBX`, and `.USDZ` (format options vary by selected engine; explicit selection on Hyper3D Low Poly).
- **Local Viewport:** Inspect local `.GLB` files up to 150 MB directly in the browser using Shaded, Shaded + Wireframe, Wireframe, and Clay modes.

## Pricing (`lowpoly3d.app/pricing`)

| Type | Plan / Pack | Price (USD) | Credits |
| --- | --- | ---: | ---: |
| Monthly Subscription | Starter | $19 / mo | 700 / mo |
| Monthly Subscription | Pro Studio | $39 / mo | 1,600 / mo |
| Monthly Subscription | Studio Max | $99 / mo | 4,500 / mo |
| Yearly Subscription | Starter / Pro Studio / Studio Max | $190 / $390 / $990 / yr | Released monthly |
| One-Time Pack (Never Expire) | Starter Pack | $25 | 700 credits |
| One-Time Pack (Never Expire) | Creator Pack | $49 | 1,600 credits |
| One-Time Pack (Never Expire) | Studio Pack | $129 | 4,500 credits |

## Engine Import Tips

- **Blender:** Use `File > Import > glTF 2.0 (.glb/.gltf)`. Inspect normals and quad loops before rigging or applying Subdivision/Decimate.
- **Unity:** Import `.GLB` via glTFast or export `.FBX` for rigged props. Configure LOD groups for distant camera ranges.
- **Godot:** Drop `.GLB` directly into `res://`. Godot imports single-mesh, single-material assets with minimal draw-call overhead.
- **Unreal Engine:** Import `.FBX` or `.GLB` via Interchange. Enable collision bounds appropriate for small props or hero assets.
- **Three.js / WebGL:** Load `.GLB` with `GLTFLoader`. Compact meshes under 3,000 triangles and 600 KB keep frame budgets predictable on mobile devices.

## Official Links

- Studio: [https://lowpoly3d.app/](https://lowpoly3d.app/)
- Pricing & Credits: [https://lowpoly3d.app/pricing](https://lowpoly3d.app/pricing)
- About & Specs: [https://lowpoly3d.app/about](https://lowpoly3d.app/about)
- Complete Low Poly Guide: [https://lowpoly3d.app/blog/what-is-low-poly](https://lowpoly3d.app/blog/what-is-low-poly)
- Low Poly vs High Poly Guide: [https://lowpoly3d.app/blog/low-poly-vs-high-poly](https://lowpoly3d.app/blog/low-poly-vs-high-poly)
- How to Make Low Poly Models with AI: [https://lowpoly3d.app/blog/how-to-make-low-poly-models](https://lowpoly3d.app/blog/how-to-make-low-poly-models)
- Support: `support@lowpoly3d.app`
