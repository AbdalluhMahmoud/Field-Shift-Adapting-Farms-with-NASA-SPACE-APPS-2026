<div align="center">

<h1>🌍 Sky Space (Field Shift): Adapting Farms with NASA Data</h1>
<h3>NASA Space Apps Challenge 2026 — Zewail City, Giza, Egypt</h3>
<p><em>An Earth-observation powered, bilingual agro-ecological decision-support platform for climate-resilient Egyptian agriculture.</em></p>

<br>

<a href="https://sky-space-omega.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-sky--space--omega.vercel.app-6c5ce7?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo"></a>
<img src="https://img.shields.io/badge/Award-Galactic_Problem_Solver-0B3D91?style=for-the-badge&logo=nasa&logoColor=white" alt="Galactic Problem Solver">
<img src="https://img.shields.io/badge/Team-6_Members-238636?style=for-the-badge" alt="6 Team Members">
<img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License">

<br><br>

<img src="assets/nasa-team.jpg" alt="Field Shift Team — NASA Space Apps Challenge 2026" width="520" style="border-radius: 10px;">
<br><br>
<img src="assets/zewail-city-space-apps.jpg" alt="Zewail City NASA Space Apps" width="380" style="border-radius: 8px;">
&nbsp;&nbsp;
<img src="assets/nasa-space-apps.jpg" alt="NASA Space Apps Logo" width="380" style="border-radius: 8px;">

<br><br>
<p><strong>📅 NOVEMBER 13–14, 2026 · 📍 Zewail City Local Event, Giza, Egypt</strong></p>

</div>

---

## 🚀 Overview & Live Demo

**Sky Space (Field Shift)** harmonizes multi-sensor **NASA Earth observation data** (**NASA POWER**, **MODIS MOD13Q1**, **SMAP**) and **ISRIC SoilGrids 2.0** with local agronomic logic to help Egyptian farmers and agricultural advisors evaluate climate-adaptive crop rotations, protect soil health, and conserve water.

- **🌐 Live Web Application:** [https://sky-space-omega.vercel.app/](https://sky-space-omega.vercel.app/)
- **🏆 Recognition:** **Galactic Problem Solver** Certificate — NASA Space Apps Challenge 2026

> **Current Status:** Live Web Platform deployed on **Vercel** + automated **Android APK** build pipeline via **Capacitor 8** & GitHub Actions.

---

## 🌟 Key Implemented Features

### 1. Live Multi-Sensor Satellite & Soil Pipeline (`src/services/nasaDataService.js`)
Queried dynamically for the exact drawn field centroid:
- **NASA POWER Daily Point API** → daily climate series, thermal stress drivers ($T_{\max}$, precipitation, solar radiation), elevation, and FAO-56 reference evapotranspiration ($ET_0$).
- **ORNL DAAC MODIS (`MOD13Q1`)** → QA-screened 16-day NDVI for the target data year **plus a 5-year historical summer baseline** for canopy-anomaly detection.
- **ISRIC SoilGrids 2.0** → topsoil clay %, sand %, soil organic carbon (SOC), nitrogen, and pH.
- **Smart Caching & Transparent Fallback:** complete live results cached for 7 days; if any external API times out, the app falls back to regional monthly presets clearly labelled `kind: "synthetic"` so the UI and engine disclose uncertainty transparently.

### 2. Agro-Ecological Rotation & What-If Simulation Engine (`src/engine/rotationEngine.js`)
- Evaluates consecutive Egyptian cropping cycles across all 3 seasons:
  - **العروة الشتوية (Shitwi):** Nov 1 – Apr 30 (Wheat, Egyptian Berseem Clover, Sugar Beet, etc.).
  - **العروة الصيفية (Seifi):** May 1 – Sep 30 (Maize, Sorghum, Soybean, Sesame, etc.).
  - **العروة النيلية (Nili):** short-duration transition crops (Cowpea, Fahl Berseem).
- Accounts for field area in **Feddans / Qirats**, irrigation efficiency ($\eta$: flood `0.55`, modified surface `0.68`, sprinkler `0.75`, drip `0.88`), canal position, and measured soil salinity ($EC_e$).
- **What-If Climate & Water Scenarios:** simulates temperature shifts (`tempDeltaC`) and water-supply changes (`waterSupplyPctDelta`) to recompute heat stress days ($>38^\circ\text{C}$) and strategy resilience.
- **Multi-Objective Weighted Scoring:** ranks rotations across farmer priorities (`water`, `soil`, `market`).
- **5-Element Transparent Evaluation Card:**
  1. **Why Suggested** — agronomic justification based on prior crops and goals.
  2. **Supporting Evidence** — satellite-derived indices (heat stress days, canopy anomalies, soil moisture).
  3. **Expected Benefits** — quantified water savings ($m^3/\text{feddan}$) and nitrogen-fixing gains.
  4. **Information Gaps** — honest disclosure of what satellites cannot observe (subsurface salinity $EC_e$, pests, spot prices).
  5. **Local Risks & Advisory Notice** — practical checkpoints for canal turns and variety maturation.

### 3. Interactive 3D Globe & 2D Parcel Mapping
- **3D Globe** (`react-globe.gl` / Three.js) with realistic Earth textures and orbital view.
- **2D Parcel Drawing** (`react-leaflet` / Turf.js) calculating field area in Feddans, Hectares, and Acres.
- **NASA GIBS Dynamic Layers:** MODIS NDVI (canopy health), SMAP root-zone soil moisture, and True Color reflectance.

### 4. Full Bilingual Support (Arabic RTL & English LTR) & Mobile APK
- Seamless Arabic (`dir="rtl"`) and English (`dir="ltr"`) interface across dashboards, modals, charts, and tutorials.
- Production-ready **Vercel** serverless API routing + **MongoDB Atlas** persistence (with graceful in-memory fallback for offline/demo runs).
- **Android APK** packaged via **Capacitor 8** and compiled automatically via GitHub Actions CI/CD.

---

## 🛰️ NASA & Earth Observation Datasets Used

| Dataset / Source | Resolution / Cadence | Agro-Ecological Purpose |
| :--- | :--- | :--- |
| **NASA POWER** | ~50 km grid / Daily | Daily climate ($T_{\max}$, $T_{\min}$, rain, solar radiation), elevation, and FAO-56 $ET_0$ calculation. |
| **MODIS (`MOD13Q1`)** | 250 m / 16-day | QA-screened NDVI vegetation health & 5-year historical summer canopy-anomaly baseline. |
| **NASA SMAP (GIBS Layer)** | 9–36 km / 2–3 day | Root-zone (0–100 cm) soil moisture overlay on the map. |
| **ISRIC SoilGrids 2.0** | 250 m static grid | Topsoil clay %, sand %, organic carbon (SOC), nitrogen, and pH. |

---

## 🏗️ Architecture & Technology Stack

<pre><code>Field-Shift-Adapting-Farms-with-NASA-SPACE-APPS-2026/
├── frontend/                     # Next.js 16 Web & Mobile App (React 19, TypeScript, Tailwind CSS v4)
│   ├── src/app/                  # Next.js App Router
│   ├── src/components/           # AgriDashboard, FarmMap, Globe3D, FarmPlannerModal, WeatherChart
│   ├── src/lib/                  # LanguageContext (AR/EN RTL), NASA GIBS/POWER client, Geo helpers
│   ├── src/types/                # TypeScript interfaces for farm data & engine contracts
│   └── android/                  # Capacitor 8 Android native project
│
├── backend/                      # Node.js + Express 5 REST API
│   ├── models/                   # User & FarmerData Mongoose schemas + fallbackStore
│   ├── routes/                   # /api/auth and /api/farm endpoints
│   └── server.js                 # Local Express server (Port 5000)
│
├── src/                          # Core Agro-Ecological & Data Engine
│   ├── engine/                   # rotationEngine.js, fieldIndices.js, referenceEt.js, cropEvidence.js
│   ├── data/                     # egyptCrops.json, cropEvidence.json, fallbackPresets.json
│   └── services/                 # nasaDataService.js (NASA POWER, MODIS, SoilGrids + caching)
│
└── .github/workflows/
    └── build-apk.yml             # Automated Android APK build workflow (GitHub Actions)</code></pre>

---

## 👥 Meet Our Team

**Six Members. One Shared Vision.**

| # | Team Member | Role | GitHub Profile |
| :---: | :--- | :--- | :--- |
| **01** | **Abdullah Mahmoud** | **Team Lead & Data Analysis** | [@AbdalluhMahmoud](https://github.com/AbdalluhMahmoud) |
| **02** | Ahmed Mahmoud | Frontend Development | [@AboAsal](https://github.com/AboAsal) |
| **03** | Ahmed Hassan | Backend Development | [@AhmedHassan-Ahmed](https://github.com/AhmedHassan-Ahmed) |
| **04** | Osama Mahmoud | Data Collection & EDA | [@Osamabably87](https://github.com/Osamabably87) |
| **05** | David Fam | Research & Deploy| [@DavidGirges1](https://github.com/DavidGirges1) |
| **06** | Georgios Marqus | Evaluation Structure & Criteria | [@GeorgiosMorkos](https://github.com/GeorgiosMorkos) |


---

## ⚙️ Getting Started (Local Development)

### Prerequisites
- **Node.js** v22+
- **MongoDB** local or Atlas URI *(optional — in-memory fallback activates automatically for demos)*
- **Java JDK 21** *(only if compiling the Android APK locally)*

### 1. Run Backend (`backend/`)
<pre><code>cd backend
npm install
npm run dev
# Runs on http://localhost:5000</code></pre>

### 2. Run Frontend (`frontend/`)
<pre><code>cd frontend
npm install
npm run dev
# Open http://localhost:3000</code></pre>

### 3. Environment Variables
**`backend/.env`:**
<pre><code>PORT=5000
MONGO_URI=mongodb+srv://YOUR_USERNAME:YOUR_PASSWORD@cluster0.mongodb.net/skyspace?retryWrites=true&w=majority
JWT_SECRET=your_jwt_secret_key_here</code></pre>

**`frontend/.env.local`:**
<pre><code>NEXT_PUBLIC_API_URL=http://localhost:5000/api</code></pre>

### 4. Vercel Deployment & Automated Android APK
- **Vercel:** Deploy the repository root (`api/index.js` routes `/api/*` requests to Express with MongoDB connection caching).
- **Android APK (CI/CD):** Every push to `main` or `dev` triggers [`.github/workflows/build-apk.yml`](.github/workflows/build-apk.yml), which builds the Capacitor static export and outputs `SkySpace-debug-apk` under **Actions → Artifacts**.

---

## 📜 Scientific Transparency & Limitations

- **Decision Support, Not Replacement:** Sky Space accelerates agronomic planning for smallholder farmers and extension officers — it does not replace on-site soil tests or local extension advice.
- **Honest Satellite Limits:** Because orbital sensors cannot directly measure subsurface salinity ($EC_e$), soil-borne pathogens, or micro-scale canal siltation, every rotation card explicitly lists its **Information Gaps**.

---

## 🙏 Acknowledgments

- **NASA Space Apps Challenge** for creating a global platform for Earth-science innovation.
- **NASA Earth Science**, **ORNL DAAC**, and **ISRIC SoilGrids** for open environmental datasets.
- **Zewail City of Science and Technology** for hosting the Giza local event.

---

<div align="center">

**🌍 Sky Space (Field Shift) — NASA Space Apps Challenge 2026**  
Zewail City Local Event · Giza, Egypt · November 13–14, 2026  
*Licensed under the [MIT License](LICENSE).*

</div>
