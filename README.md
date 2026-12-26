# 🗺️ TutaMaps — Intelligent Pedestrian Navigation & Comfort-First Walking Routes

> **International Hackathon 5.0 — Final Round | Domain 1: Open Challenge Solutions**  
> **Organized by:** Kalaignarkarunanidhi Institute of Technology (KIT), Coimbatore, India · with **ECLearnix EdTech LLC, USA**  
> **Team:** **Quantuxx** · **Tagline:** *Walk Smart. Live Safe.*  
> **Live Prototype:** [https://tutamaps.vercel.app](https://tutamaps.vercel.app) · **Local Host:** `http://localhost:5500`

---

## 📌 Abstract & Overview

**TutaMaps** is a browser-based, pedestrian-first walking navigation web application built with **open data and zero paid API keys**. While conventional map apps optimize for vehicular speed and shortest distance, TutaMaps evaluates **multiple walking corridors** using five real-world pedestrian factors—**safety, shade or tree cover, street lighting, water availability, and route directness**—so walkers can choose a cooler, safer, and more comfortable route right from any web browser.

Starting with a Coimbatore focus (KIT Coimbatore campus, Kannampalayam & Sulur), TutaMaps pairs **mode-adaptive route scoring** (`Normal`, `Heat`, and `Night`) with live GPS guidance, landmark-based turn directions, emergency amenity mapping, and side-by-side route comparisons.

---

## 🚨 Problem Statement — The Pedestrian Gap

Most map applications are engineered for cars, prioritizing travel time and shortest distance. For people on foot—especially students, women, older adults, and heat-sensitive commuters—this creates real, everyday risks:

| Gap | Real-World Challenge |
| :--- | :--- |
| **01. Isolated Stretches** | Quiet streets with few people around make walkers feel unsafe, especially after dark. |
| **02. Unlit Streets** | The shortest route ignores street lights, pushing evening walks onto dark corridors. |
| **03. Heat & No Shade** | With little tree cover, the fastest route is often the hottest and most exhausting. |
| **04. Hidden Hazards** | Potholes, open drains, and broken footpaths never appear on distance-only maps. |

> **Shortest Route ≠ Best Route for a Walker.**  
> *Our focus: recommend walking routes using shade, light, safety, water, and directness—not just distance.*

---

## 🎯 Objectives & Innovation

### Project Objectives
- Suggest **safer walking routes** tailored to pedestrians rather than vehicles.
- Prioritize **shade and cooler paths** during hot daytime hours.
- Identify **well-lit, active streets** for evening and night walks.
- Highlight **potholes and footpath hazards** (planned field-data & reporting layer).
- Show **drinking water and nearby amenities** (hospitals, pharmacies, shops, restrooms).
- Provide **live GPS guidance**, landmark-based turns, and transparent **Walk Scores (0–100)**.

### What Makes TutaMaps Innovative
- **Mode-Based Route Scoring** — dynamically adapts factor weights across `Normal`, `Heat`, and `Night` modes.
- **Comfort Route vs. Direct Shortcut Comparison** — side-by-side visual and numerical contrast with the highest-scoring route ranked first.
- **Eco-Friendly & Open Architecture** — runs in any browser with **no installation** and **no paid API keys**.
- **Inclusive Navigation** — designed for everyday walkers, seniors, kids, and wheelchair users.

---

## 🔄 Solution Workflow

```mermaid
flowchart LR
    S1["1. Enter Start &\nDestination"] --> S2["2. Choose Mode\n(Normal / Heat / Night)"]
    S2 --> S3["3. Search Locations\n(Landmarks, Photon,\nNominatim)"]
    S3 --> S4["4. Generate Routes\n(OSRM Shortest +\nParallel Paths)"]
    S4 --> S5["5. Calculate Walk Score\n(0–100 Across 5 Factors)"]
    S5 --> S6["6. Compare Routes\n(Recommended vs.\nDirect Shortcut)"]
    S6 --> S7["7. Navigate Live\n(GPS, Landmark Turns,\nHeat / Night Tips)"]
```

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    User["🚶 User (Web Browser)"] --> UI["🖥️ Frontend\nHTML5, CSS3, JavaScript, Leaflet.js"]
    UI --> Search["🔍 Location Search & Geocoding\nCoimbatore Landmarks · Photon · Nominatim"]
    Search --> Router["🛣️ Walking Route Engine\nOSRM (Shortest + Nearby Parallel Paths)"]

    subgraph Data["🌐 Open Map & Environmental Data Sources"]
        OSM["OpenStreetMap / HOT\n& Esri Community Tiles"]
        Sun["SunCalc / NOAA Solar Data\n(Solar Altitude & Shadow Angle)"]
        Weather["Open-Meteo Weather API\n& Sentinel-2 NDVI Concept"]
    end

    OSM --> Router
    Sun --> Scorer
    Weather --> Scorer
    Router --> Scorer

    Scorer["📐 Walk Score Engine (0–100)\nSafety · Tree Cover · Lighting · Water · Directness\n(Adaptive Weights: Normal / Heat / Night)"]
    Scorer --> Output["📱 Navigation Output\nRoute Comparison · Live GPS · Landmark Turns · Safety Tips"]
```

---

## 📐 Walk Score Mathematical Formula

TutaMaps calculates a **Walk Score on a scale of 0 to 100** for every candidate walking route using a weighted sum of five factors:

$$\text{Walk Score} = \sum (\text{Factor Score} \times \text{Factor Weight})$$

$$\text{Walk Score} = (\text{Safety} \times w_1) + (\text{Shade} \times w_2) + (\text{Lighting} \times w_3) + (\text{Water} \times w_4) + (\text{Directness} \times w_5)$$

### Factor Weights by Walking Mode

The same route can receive different Walk Scores across modes because the importance of each factor changes based on pedestrian needs:

| Evaluation Factor | 🚶 Normal Mode (Balanced) | ☀️ Heat Mode (Shade Priority) | 🌙 Night Mode (Lighting Priority) |
| :--- | :---: | :---: | :---: |
| **🛡️ Pedestrian Safety** | **0.25** (25%) | 0.15 (15%) | **0.30** (30%) |
| **🌿 Shade / Tree Cover** | 0.20 (20%) | **0.45** (45%) ⭐ | 0.10 (10%) |
| **💡 Street Lighting** | 0.20 (20%) | 0.05 (5%) | **0.35** (35%) ⭐ |
| **🚰 Water Availability** | 0.15 (15%) | **0.25** (25%) | 0.10 (10%) |
| **🧭 Route Directness** | 0.20 (20%) | 0.10 (10%) | 0.15 (15%) |
| **Total Weight** | **1.00 (100%)** | **1.00 (100%)** | **1.00 (100%)** |

> *“We don’t change the destination; we change what matters most when selecting the walking route.”*  
> TutaMaps always ranks and highlights the **highest-scoring route** for the selected mode first.

> **Data Transparency Note:** Routes are generated using the OSRM walking (`foot`) server. Environmental factors (shade, lighting, safety, and water scoring) currently combine live/open data with heuristic estimates where explicit surveyed OSM tags are unavailable.

---

## 🌟 Key Features

| Feature | Description |
| :--- | :--- |
| **Smart Route Planning** | Finds safer and more comfortable walking routes alongside direct shortcuts. |
| **Safety First** | Prioritizes pedestrian-friendly streets and hospital/pharmacy proximity over isolated roads. |
| **Weather Aware** | Integrates live temperature and UV context via Open-Meteo to guide Heat Mode choices. |
| **Green Routes** | Highlights shaded corridors using solar altitude calculations (SunCalc / NOAA solar model). |
| **Transparent Walk Score (0–100)** | Interactive **"How We Calculate"** modal and real-time 5-factor breakdown bars with dynamic mode weights. |
| **Route Tips** | Provides practical heat, night, and hydration safety tips along the journey. |
| **Compare Routes** | Displays recommended route in active mode color (Green / Orange / Purple) with alternatives in subtle dashed grey. |
| **Emergency Amenities** | Clean, de-clustered vector SVG pins for Hospitals, Water ATMs, Pharmacies, Shops, and Restrooms. |
| **Inclusive Navigation** | Supports Normal, Senior/Gentle, With Kids, and Wheelchair walking pace profiles. |
| **Live GPS & Voice Guidance** | Browser geolocation tracking, landmark-based turns, and spoken navigation instructions. |
| **Bilingual & SOS Support** | English / Tamil interface support, plus quick emergency SOS contacts (108 / 112 / Campus Security) and live trip sharing. |

---

## 🧰 Technical Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Frontend** | HTML5, CSS3, Plain JavaScript |
| **Map Interface** | Leaflet.js |
| **Map Data & Tiles** | OpenStreetMap / HOT, Esri Community Tiles, Google Hybrid Satellite view |
| **Walking Routing** | OSRM (Open Source Routing Machine — foot profile) |
| **Location Search & Geocoding** | Photon, Nominatim, local Coimbatore landmark list |
| **Environmental & Solar Data** | SunCalc / NOAA solar algorithms, Open-Meteo API, Sentinel-2 NDVI (reference model) |
| **Navigation** | Browser Geolocation / Live GPS, Web Speech API (Voice Guidance), landmark-based turn guidance |
| **Deployment** | Browser-based live prototype hosted on **Vercel** — zero paid API keys |

---

## ⚖️ Comparison with Existing Solutions

| Existing Solution | Where It Falls Short for Walkers | TutaMaps Approach |
| :--- | :--- | :--- |
| **General Map Apps** (e.g., Mappls, Bing Maps) | Mainly optimize time and distance | Scores routes on comfort, shade, lighting, safety, and water |
| **Walk Score** | Rates a neighborhood by nearby amenities | Scores **each individual walking route** |
| **OpenTripPlanner** | General trip planner; comfort is not the focus | Dedicated **Normal, Heat, and Night** walking modes |
| **Research Heat Models** (e.g., RayMan) | Academic research tools, not walking navigation | Live browser app with **GPS guidance & route comparison** |

---

## 📈 Expected Impact Analysis

| Area | Expected Impact *(to be field-validated)* |
| :--- | :--- |
| **Social** | Safer-feeling walks for women, students, and older adults |
| **Health** | Reduced heat exposure through shaded, hydration-aware routes |
| **Academic** | Campus walking data for student mobility research |
| **City / Industry** | Clearer visibility into where street lighting and footpaths need attention |
| **Environment** | Encourages walking instead of short vehicle trips |

---

## 🛠️ Challenges & Future Enhancements

| Challenge | How We Handle It |
| :--- | :--- |
| Shortest route may not be comfortable | Evaluate nearby parallel pedestrian paths, not only the shortest line |
| GPS jitter while standing still | Ignore low-speed movement drift below `0.35 m/s` |
| No budget for paid APIs | Built completely on open data and free open-source tools |
| Limited lighting & hazard data | Field-check starting on KIT campus and tune factor weights |

### Roadmap
1. **Next:** KIT Coimbatore campus field testing and weight tuning.
2. **Then:** Street-lamp data integration and community hazard reporting.
3. **Later:** Image-based footpath crack and dark-lamp detection.
4. **Scale:** Expand to Chennai, Bengaluru, and Hyderabad.

---

## 🚀 How to Run Locally

```bash
# Clone the repository
git clone https://github.com/kalaiyx/tutamaps.git
cd tutamaps

# Start a local static server
python -m http.server 5500
```

Open **[http://localhost:5500](http://localhost:5500)** in your browser.  
Or try the live prototype directly at **[https://tutamaps.vercel.app](https://tutamaps.vercel.app)** — no installation required.

---

## 👥 Team Quantuxx · International Hackathon 5.0

**Domain 1 — Open Challenge Solutions**  
**Institution:** Kalaignar Karunanidhi Institute of Technology (KIT), Coimbatore, Tamil Nadu, India

| S.No | Hackathon ID | Team Member | Role | Designation |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `ECLIH5O0101` | **Kalaiyarasu K** | SPOC / Team Lead | UG Student |
| 2 | `ECLIH5O1472` | **Bhavana N** | Research Analyst | UG Student |
| 3 | `ECLIH5O1411` | **Ritthin J** | Developer | UG Student |
| 4 | `ECLIH5O1486` | **Keerthana S.J** | Tester | UG Student |
| 5 | `ECLIH5O1505` | **Pavithra V** | Documentation Lead | UG Student |

---

*Built by **Team Quantuxx** at Kalaignar Karunanidhi Institute of Technology (KIT), Coimbatore, for **International Hackathon 5.0 — Final Round** (with **ECLearnix EdTech LLC, USA**).*  
***Smarter Navigation. A Safer Tomorrow.***
