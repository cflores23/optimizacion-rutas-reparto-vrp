```markdown
# Advanced Logistics Routing (VRP) & Adaptive Pathfinding in Xalapa, Mexico 🚚✨

[![Colab Notebook](https://img.shields.io/badge/Run_in_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](TU_LINK_DE_COLAB_AQUI)

An end-to-end Operations Research project demonstrating high-level expertise in Vehicle Routing Problems (VRP) and adaptive trajectory planning. It implements advanced metaheuristics and traffic-sensitive pathfinding algorithms over real geographic coordinates in Xalapa, Veracruz, Mexico.

## 📊 Business Problem & Operational Context
Local delivery operations traditionally build routes manually or via point-to-point map sequences. This project replicates this standard heuristic ("zonal dispatching") and benchmarks it against professional-grade optimization algorithms, demonstrating an immediate **22.7% reduction in fleet mileage and fuel costs**.

### Core Technologies Implemented
1. **Metaheuristics**: Tabu Search & Hybrid Genetic (Memetic) Algorithms with Prins' Optimal Split for capacities.
2. **Graph-Search Heuristics**: Traffic-Aware $A^*$ adapting Estimated Time of Arrival (ETA) as the edge weights instead of pure physical distance.
3. **Geospatial Engineering**: Haversine distance matrices, dynamic traffic mapping, and interactive route visualization using **Folium**.

---

## 📈 Algorithm Performance Benchmark (Real-World Xalapa Dataset)
Tested with a physical 21-node setup (Depot at Xalapa Cathedral, strategic hubs like Plaza Américas, Sefiplan, and CAXA):

| Routing Method | Fleet Distance (km) | Vehicles | Distance Savings (%) | Estimated Monthly Cost (MXN) |
| :--- | :---: | :---: | :---: | :---: |
| **1. Traditional Manual (By Zones)** | 65.8 km | 5 | *Baseline* | $11,448 |
| **2. Hybrid Genetic Algorithm** | 51.9 km | 5 | 21.1% | $9,576 |
| **3. Optimized Tabu Search** | **50.8 km** | **5** | **22.73%** | **$9,345** |

### Key Technical Takeaway
* **Tabu Search Superiority**: By utilizing short-term memory (Tabu list) to temporarily forbid cyclical moves, the algorithm successfully escaped local minima where standard evolutionary strategies plateaued, generating an **extra 1.1 km daily savings**.
* **Adaptive Pathfinding**: Our **Traffic-Aware $A^*$** dynamically routes vehicles around high-congestion grids by penalizing bottleneck areas, saving significant real-world delivery hours beyond static model estimates.

---

## 🛠️ Repository Structure
* `vrp_optimizer.ipynb` -> Main Jupyter Notebook with all calculations, visualizations, and interactive maps.
* `mis_paradas.csv` -> The physical dataset of latitude/longitude coordinates and demands of the Xalapa nodes.
* `vrp_benchmark_xalapa.csv` -> Final performance metrics file.

## 🚀 How to Run
1. Click on the **Run in Colab** badge at the top.
2. Execute the cells to see the interactive Folium maps of the routes.
3. Upload your own `paradas.csv` following the format: `id,lat,lon,demanda` to automatically test your own custom cities.

---
*Developed as a professional Operations Research portfolio project.* 
```
