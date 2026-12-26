# Blender Assets Library

A general-purpose collection of **3D scenes, dioramas, environments, props, and vehicles** built in **Blender**, organized for easy reuse across **Blender**, **Unity**, **Unreal Engine 5**, **AR/VR projects**, and personal renders.

---

## Asset Library Summary

| Category | Assets | Total Triangles | Formats |
| :--- | :---: | :---: | :---: |
| **Scenes & Dioramas** | 1 | 124,097 | `.blend`, `.fbx` |
| **Environments** | 3 | 178,696 | `.fbx` |
| **Props & Vehicles** | 9 | 73,378 | `.fbx` |
| **Total** | **13** | **376,171** | **`.blend` / `.fbx`** |

> Previews were rendered directly from the source assets in **Blender 5.2 (EEVEE, AgX)**.

---

## Repository Structure

```text
blender-assets/
├── assets/
│   ├── scenes/         # Complete animated scenes & dioramas (.blend)
│   ├── environments/   # Game-ready & architectural environments (.fbx / .blend)
│   └── props/          # Standalone furniture, electronics, survival & hero props
└── previews/           # Rendered showcase thumbnails & detail shots
```

---

## Scenes & Dioramas

### Retro Maximalist Bedroom Diorama

![Retro Maximalist Bedroom Diorama — Golden Hour](previews/retro_bedroom_diorama.jpg)

| Metric | Details |
| :--- | :--- |
| **Files** | [retro_bedroom_diorama.blend](assets/scenes/retro_bedroom_diorama.blend) *(38.2 MB — packed)* · [retro_bedroom_diorama.fbx](assets/scenes/retro_bedroom_diorama.fbx) *(40.3 MB — embedded textures + animation)* |
| **Geometry** | **230** mesh objects (**248** total) · **94,511** verts · **124,097** tris |
| **Materials & Textures** | **98** materials · **19** packed image textures (incl. **15** unique retro posters) |
| **Dimensions** | `4.2 × 3.8 × 2.7 m` interior room cutaway (plus exterior foliage) |
| **Collections** | `01_Architecture`, `02_Furniture`, `03_WallDecor`, `04_HeroProps`, `05_Lighting_FX`, `06_Camera` |
| **Animation & Cameras** | **360 frames @ 30 FPS** (12s multi-camera edit with **5** marker-cut cameras, sunset-to-twilight lighting shift, lava lamp blobs, CRT scanlines, swaying foliage/pothos, rocking chair, clock pendulum, blinking VU meter & dust motes) |
| **Renderer** | **Blender 5.2 — EEVEE** (Raytracing enabled, AgX Medium High Contrast, Fog Glow + Lens Dispersion compositor) — Cycles-compatible shaders |

| Desk & Retro Media Rack | Unique Poster Gallery Wall |
| :---: | :---: |
| <img src="previews/retro_bedroom_diorama_desk.jpg" width="420" alt="Desk and Retro Media Rack" /> | <img src="previews/retro_bedroom_diorama_wall.jpg" width="420" alt="Unique Poster Gallery Wall" /> |

| Lava Lamp & Nightstand Detail | Cozy Twilight Outro |
| :---: | :---: |
| <img src="previews/retro_bedroom_diorama_lava.jpg" width="420" alt="Lava Lamp and Nightstand" /> | <img src="previews/retro_bedroom_diorama_twilight.jpg" width="420" alt="Twilight Outro" /> |

---

## Environments

![Environments & Survival Showcase Banner](previews/hero_banner.jpg)

| Preview | Asset | Details | File |
| :---: | :--- | :--- | :--- |
| <img src="previews/floodedsmallcity.jpg" width="320" alt="Flooded Small City" /> | **Flooded Small City** | **458** meshes · **146,824** tris · **58** materials (packed textures)<br>Size: `840 × 840 × 70.3 m` · Hospital w/ helipad, burning building, dock, flooded streets & surrounding trees. | [FloodedSmallCity.fbx](assets/environments/FloodedSmallCity.fbx) *(8.68 MB)* |
| <img src="previews/bunker.jpg" width="320" alt="Bunker" /> | **Bunker** | **21** meshes · **15,931** tris · **10** materials (**21** packed textures)<br>Size: `20 × 18 × 7.53 m` · Concrete bunker enclosure with interior access and ladder. | [Bunker.fbx](assets/environments/Bunker.fbx) *(6.30 MB)* |
| <img src="previews/barrier_and_exit_sign.jpg" width="320" alt="Barrier and Exit Sign" /> | **Barrier & Exit Sign** | **24** meshes · **15,941** tris · **11** materials<br>Size: `60 × 60 × 7.43 m` · Concrete structure with interior barrier and exit signage setup. | [Barrier and exit sign.fbx](assets/environments/Barrier%20and%20exit%20sign.fbx) *(394 KB)* |

---

## Props & Vehicles

| Preview | Asset | Details | File |
| :---: | :--- | :--- | :--- |
| <img src="previews/generator.jpg" width="300" alt="Portable Generator" /> | **Portable Generator** | **103** meshes · **12,004** tris · **12** materials<br>Size: `0.96 × 0.55 × 0.58 m` · Wheeled emergency generator with gauge, outlets & tubular frame. | [Generator.fbx](assets/props/Generator.fbx) *(466 KB)* |
| <img src="previews/flare_gun_kit.jpg" width="300" alt="Flare Gun Kit" /> | **Flare Gun Kit** | **82** meshes · **12,072** tris · **12** materials<br>Size: `0.35 × 0.35 × 0.23 m` · Flare launcher pistol with open hard case & 6 colored cartridges. | [Flare_Gun_Kit.fbx](assets/props/Flare_Gun_Kit.fbx) *(422 KB)* |
| <img src="previews/radio_walkietalkie.jpg" width="300" alt="Radio & Walkie-Talkie" /> | **Radio & Walkie-Talkie** | **101** meshes · **10,712** tris · **14** materials<br>Size: `0.50 × 0.16 × 0.38 m` · Solar hand-crank emergency radio + handheld walkie-talkie. | [Radio_WalkieTalkie.fbx](assets/props/Radio_WalkieTalkie.fbx) *(441 KB)* |
| <img src="previews/volcanic_gas_mask.jpg" width="300" alt="Volcanic Gas Mask" /> | **Volcanic Gas Mask** | **46** meshes · **18,960** tris · **10** materials<br>Size: `0.23 × 0.26 × 0.22 m` · Dual-filter respirator gas mask with visor goggles & head straps. | [Volcanic_Gas_Mask.fbx](assets/props/Volcanic_Gas_Mask.fbx) *(489 KB)* |
| <img src="previews/fireextinguisher.jpg" width="300" alt="Fire Extinguisher" /> | **Fire Extinguisher** | **15** meshes · **9,788** tris · **8** materials<br>Size: `0.26 × 0.17 × 0.60 m` · 5 kg dry-powder fire extinguisher with hose, gauge & safety pin. | [fireextinguisher.fbx](assets/props/fireextinguisher.fbx) *(260 KB)* |
| <img src="previews/lifejacket.jpg" width="300" alt="Life Jacket & Lifebuoy" /> | **Life Jacket & Lifebuoy** | **2** meshes · **4,816** tris · **8** materials<br>Size: `1.74 × 0.86 × 0.56 m` · Flotation vest with buckle straps + rescue lifebuoy ring. | [lifejacket.fbx](assets/props/lifejacket.fbx) *(92 KB)* |
| <img src="previews/helicopter.jpg" width="300" alt="Low-Poly Helicopter" /> | **Helicopter** | **14** meshes · **870** tris · **4** materials<br>Size: `3.57 × 12.69 × 5.09 m` · Lightweight stylized rescue/evac helicopter. | [Helicopter.fbx](assets/props/Helicopter.fbx) *(75 KB)* |
| <img src="previews/rooftopaccess.jpg" width="300" alt="Rooftop Access Ladder" /> | **Rooftop Access Platform** | **1** mesh · **1,620** tris · **6** materials<br>Size: `1.54 × 1.78 × 4.85 m` · Steel wall ladder, safety grating deck & yellow railing. | [rooftopaccess.fbx](assets/props/rooftopaccess.fbx) *(44 KB)* |
| <img src="previews/manholecover.jpg" width="300" alt="Manhole & Cover" /> | **Manhole Shaft & Cover** | **2** meshes · **2,536** tris · **6** materials<br>Size: `1.32 × 0.86 × 1.38 m` · Open cylindrical shaft with detached patterned lid. | [manholecover.fbx](assets/props/manholecover.fbx) *(64 KB)* |

---

## How to Use

- **`.blend` scenes & dioramas (Blender 5.2+):** Open directly in Blender—all textures are packed inside the file. For animated scenes, press **Spacebar** in Camera View (`Numpad 0`) to preview timeline cuts and animations.
- **`.fbx` models (Blender / Unity / Unreal Engine 5):**
  - **Blender:** `File → Import → FBX (.fbx)`
  - **Unreal Engine 5:** Drag any `.fbx` into the Content Browser (enable *Combine Meshes* for single-piece props).
  - **Unity:** Drop the `.fbx` directly into your `Assets/` folder.

> **Note:** `retro_bedroom_diorama.blend`, `retro_bedroom_diorama.fbx`, `Bunker.fbx`, and `FloodedSmallCity.fbx` include packed/embedded textures. Other FBX assets use clean material slots ready for custom PBR texturing or engine shaders.

---

## Author

**Ujwal R**
