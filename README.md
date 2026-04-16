[**🔗 Open Pokémon Visualizer**](https://anweshsinghal99-maker.github.io/pokemon-visualizer/)

# PokeVector-3D: Pokemon Stat Visualization

This project is a high-performance, WebGL-powered 3D visualization tool designed to map the multifaceted data of the Pokémon universe into a single, navigable vector field. By utilizing a **3D Vector-Arrow Cloud** method, it separates physical presence from special/speed attributes, allowing for immediate visual identification of "tanks," "glass cannons," and "legendaries."

---

## 🚀 Key Features

* **Six-Dimensional Mapping:**
    * **X-Axis:** HP
    * **Y-Axis:** Defense
    * **Z-Axis:** Attack
    * **Arrow Length:** Speed
    * **Horizontal Angle ($\theta$):** Special Attack
    * **Vertical Angle ($\phi$):** Special Defense
* **High Performance:** Built with **Vanilla JavaScript** and **Three.js** using `InstancedMesh` to maintain 60 FPS even with 1,000+ entities.
* **Interactive UI:** Glassmorphism side panel displaying Pokémon sprites and detailed stats via `Raycaster` selection.
* **Dynamic Search:** Real-time filtering to highlight specific Pokémon within the 3D cloud.
* **Pro-Level Optimization:** Includes Stat Normalization (0-100 scale), Frustum Culling, and Billboarding for seamless navigation.

---

## 🛠️ Technical Stack

* **Core:** Three.js (via CDN)
* **Rendering:** WebGL
* **Controls:** OrbitControls (Zoom, Rotate, Pan)
* **Styling:** CSS3 Glassmorphism & Flexbox
* **Data Parsing:** JSON/CSV ready with a `loadData()` placeholder.

---

## 📊 The Mapping Logic

The visualization relies on the distinction between physical and special stats. 

| Dimension | Attribute | Visual Representation |
| :--- | :--- | :--- |
| **Position** | HP, Attack, Defense | Coordinates in 3D Space |
| **Magnitude** | Speed | Length of the Vector Arrow |
| **Direction** | Sp. Atk, Sp. Def | Angular orientation of the Arrow |
| **Color** | Base Stat Total | Viridis/Plasma Gradient (High = Yellow/Light) |

> **Why this works:** Outliers become visually obvious. For example, a Pokémon like **Blissey** will appear far along the X-axis (High HP) but will have a very short arrow, while **Deoxys-Speed** will be defined by its massive vector length regardless of its position.

---

## 📖 How to Use

1.  **Deployment:** Open the live link above or run the `index.html` file in any modern web browser.
2.  **Navigation:** * **Left Click + Drag:** Rotate the cloud.
    * **Right Click + Drag:** Pan through the space.
    * **Scroll:** Zoom in/out.
3.  **Interaction:** * Click on any point or arrow to view the Pokémon's profile in the side panel.
    * Use the search bar at the top right to locate a specific species.
4.  **Data Integration:** Ensure your data source follows the schema: 
    * `Name, HP, Attack, Defense, Sp_Atk, Sp_Def, Speed, Total`

---

## ⚡ Performance Optimization Tips

To ensure "Lag-Free" exploration, the system implements:
* **Normalization:** All base stats (1-255) are mapped to a $0–100$ scale to keep the camera frustum manageable.
* **Label LOD:** Names and labels only render upon hovering or at specific zoom thresholds to prevent text-clutter and draw-call overhead.
* **Instancing:** Base geometry is drawn in a single call rather than creating 1,000 individual meshes.
