# So Fine — Real-Time 3D Bespoke Shoe Configurator (Case Study)

> **Historical Portfolio Archive (2016–2017)**  
> *Note: The original source code for this project is no longer available. This repository serves as a technical case study documenting the product design, architecture, production constraints, and engineering lessons learned from building an in-store 3D retail kiosk.*

---

## Overview

**So Fine (*So Fine Zapatos a la Medida*)** was a bespoke women's footwear brand in Bucaramanga, Colombia. To bridge the gap between handcrafted shoemaking and retail customer experience, I designed and built a **real-time 3D web-based shoe configurator** deployed on a local server powering an in-store **Planar touchscreen kiosk**.

Customers could walk into the store, design their own shoes from scratch alongside retail staff, and preview every structural and material change in real time before placing a custom order.

![So Fine In-Store Kiosk](./assets/kiosk-in-use.jpg)
*Customers interacting with the 3D configurator on the in-store touchscreen kiosk.*

---

## Product & User Experience

To avoid overwhelming shoppers with 20+ base silhouettes and hundreds of options at once, the application used a **5-step progressive disclosure wizard** that narrowed down the catalog before launching the 3D viewport:

1. **Select a Base Model (*Elige un modelo*):** Choose the foundational category (*Peep Toes*, *Platform*, *Sandals*, or *Flat*).
2. **Select Heel Type (*Elige el tipo de tacón*):** Filter available models by heel shape.
3. **Select Heel Height (*Elige tu altura*):** Narrow the selection by elevation (*Low*, *Medium*, or *High*).
4. **Choose a Specific Style (*Dale un estilo*):** Pick the exact shoe silhouette from a filtered grid matching the previous criteria.
5. **Customize Colors, Materials & Textures (*Dale tu propio estilo*):** Launch the selected model in the real-time Three.js 3D viewport to swap finishes across 7 material collections (*Arte-multicolor*, *Cristal*, *Metalizados*, *Pelo*, *Satín*, *Texturas*, and *Venecia*), choose shoe size, and view real-time pricing.

![5-Step Customization Workflow](./assets/workflow-steps.jpg)
*The 5-step guided wizard leading from category and heel filtering into the real-time 3D customizer.*

![Configurator Interface](./assets/configurator-ui.jpg)
*Real-time 3D viewport with soft studio lighting alongside the material swatch panel and pricing summary.*

![Material Variations](./assets/material-variants.jpg)
*Examples of dynamically rendered shoe models and texture combinations.*

---

## Technical Stack (2016–2017)

| Layer | Technology / Approach |
| :--- | :--- |
| **3D Asset Pipeline** | **Blender** (modeling 20+ base shoes, modular heels, buckles, and UV-mapped textures) |
| **3D Rendering** | **Three.js** (HTML5 `<canvas>` / WebGL) |
| **Frontend Logic** | **jQuery** (local minified build), HTML5, CSS3 |
| **Deployment** | **On-premise local server** serving a dedicated in-store touchscreen kiosk |

---

## Engineering Challenges & Lessons Learned

Building a heavy 3D web application in 2016 for modest retail kiosk hardware surfaced several real-world performance bottlenecks. Looking back, these constraints provided some of the most valuable architectural lessons of my early software engineering career.

### 1. Monolithic HTML & DOM Bloat
* **The Issue:** Every shoe component, accessory, and material swatch was hardcoded directly into the HTML as an individual `<div>` with a unique `id` to bind click events to the Three.js scene. This resulted in a massive DOM tree and slow initial page parsing.
* **The Fix (Same-Era Stack):** Decouple data from markup by storing the catalog in a structured `catalog.json` file, dynamically injecting only the active category's swatches via jQuery, and replacing hundreds of individual click listeners with a single **event delegation** handler using `data-*` attributes.

### 2. HTTP/1.1 Asset Bottlenecks
* **The Issue:** Even on a local network, loading hundreds of individual thumbnail images and 3D assets simultaneously hit browser HTTP/1.1 concurrent connection limits (~6 parallel requests per host), causing long queuing delays at startup.
* **The Fix (Same-Era Stack):** Combine category thumbnails into **CSS Spritesheets** (reducing hundreds of HTTP requests to one per tab), enable **Gzip compression** on the local server for text-based 3D exports (such as Three.js JSON / OBJ files), and leverage the 5-step wizard to **lazy-load** only the selected shoe's meshes and textures on Step 5 with in-memory caching.

### 3. Three.js / WebGL GPU Memory (VRAM) Leaks
* **The Issue:** After a customer rapidly cycled through dozens of textures and heel geometries, the 3D viewport would occasionally freeze. Because JavaScript's Garbage Collector does not automatically free GPU buffers, unreferenced Three.js geometries, materials, and textures accumulated until VRAM was exhausted (`CONTEXT_LOST_WEBGL`).
* **The Pragmatic Workaround:** We added a **"Recargar" (Reload)** button in the top corner of the control panel that served a dual purpose: resetting the customer's design workflow and triggering a full page reload to destroy the WebGL context and flush GPU memory.
* **The Proper Fix:** Explicitly dispose of Three.js GPU resources (`geometry.dispose()`, `material.dispose()`, `texture.dispose()`) before swapping parts, and reuse existing `THREE.Material` instances by updating their texture maps in place rather than instantiating new materials on every click.

---

## How I Would Architect This Today

If rebuilding the So Fine 3D configurator with modern web standards, the architecture would evolve to:
* **Asset Format:** Binary **glTF / GLB** with **Draco** mesh compression and **KTX2 / Basis Universal** GPU-compressed textures to cut payload sizes by 80–90% and eliminate CPU texture decoding spikes.
* **Frontend & 3D Engine:** **React / Vue** paired with modern **Three.js** (or **React Three Fiber**) for declarative scene graph management, automatic resource disposal, and component-driven state.
* **Performance & Offline Resilience:** **HTTP/2** multiplexing, **Service Workers** for instant offline kiosk caching, and `InstancedMesh` / material pooling for zero-jank real-time swapping.

---

## Repository Structure

```text
.
├── README.md
└── assets/
    ├── kiosk-in-use.jpg
    ├── workflow-steps.jpg
    ├── configurator-ui.jpg
    └── material-variants.jpg