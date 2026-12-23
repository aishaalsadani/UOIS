# 🏙️ UOIS: Urban Operations Intelligence System

**From citizen request to verified action: one evidence chain across eight city service pillars.**

**UOIS** (Urban Operations Intelligence System) is an integrated smart-city platform for the Oasis District. It was built during an AI & Data Analysis training program at the **Administrative Capital for Urban Development (ACUD)**, Oct–Nov 2026. It turns citizen complaints and city operations data into comparable pillar KPIs, validated early warnings, AI-classified service requests, complaint forecasts and "what-if" decision simulations.

> ⚠️ **All data is synthetic** and was generated with AI for training purposes. It contains no real ACUD or citizen data.

🔗 **Live demo:** [uois.vercel.app](https://uois.vercel.app) (City Map and UOIS dashboard) · [uois.vercel.app/forecast](https://uois.vercel.app/forecast) (Executive Dashboard and Forecast)

> The live demo is the front end only. AI features that need the Python backend (BERT classification, live early-warning scoring, cost recompute) show as offline there. Run the platform locally to use them.

![Executive dashboard](Output/build/shots/dash1_1280.png)

---

## ✨ Features

| Module | What it does |
|---|---|
| 🗺️ **City Map** | An interactive map of the district's six zones, showing service requests, service centres and operational layers |
| 📊 **Executive Dashboard** | KPI cards for 8 pillars (Water, Waste, Environment, Energy, Buildings & Facilities, Mobility & Traffic, Public Safety, Government & Citizen Services), built on one shared standard |
| 🤖 **AI Complaint Classifier** | A fine-tuned **MARBERTv2** (BERT) model that classifies Arabic, Franco-Arabic and English complaints into 16 categories: **96.8% accuracy, 0.968 macro-F1** |
| 🔒 **PII Sanitization** | Masks national IDs, phone numbers, cards and emails before a complaint is stored |
| 📈 **Complaints Forecast** | **LightGBM** models forecast daily complaints per zone and category, with 80% confidence bands |
| 🧪 **Decision Lab** | A 60-day simulator that answers "what if we fix one problem in one zone?" and ranks the 10 best interventions |
| ⚠️ **Early Warning** | Sensor-first warnings (for example, a water pressure drop), confirmed by independent evidence before an alert is raised |
| ✅ **Verification Engine** | Checks complaints and alerts against sensor evidence using explicit rules (confirmed, false alarm, insufficient or conflicting evidence), plus a **Random Forest** model that predicts true vs false alarms (trained on synthetic data) |
| 💰 **Cost of Delay Engine** | Turns open faults and losses into cost and risk per pillar, with repair-time scenarios and a 0–100 risk index |
| 💬 **UOIS AI Assistant** | A chat assistant that opens zones and boards from typed commands (e.g. "Show Zone 3") |

## 🏗️ Architecture

```
Citizen portal ──► Flask API (citizen_app.py) ──► BERT classifier ──► service_requests.csv
                        │
                        ├── /api/forecast, /api/simulate ──► LightGBM forecasts + 60-day simulator
                        ├── /api/ew/*                    ──► Early-warning ML model
                        ├── /api/cost/*                  ──► Cost Engine
                        └── /dashboard                   ──► oasis_city_system.html (UOIS UI)
```

## 🛠️ Tech Stack

- **Backend:** Python, Flask
- **AI/ML:** PyTorch, Hugging Face Transformers (MARBERTv2), LightGBM, scikit-learn, SciPy
- **Data:** Pandas, NumPy
- **Frontend:** HTML, CSS, JavaScript, Plotly, Mapbox GL
- **Testing:** pytest

## 🚀 Getting Started

### Option 1: Dashboard only (no Python needed)
Open `oasis_city_system.html` or `Output/dash_1.html` in any modern browser.

### Option 2: Full platform with the AI services
```bash
python -m venv .venv
.venv\Scripts\activate          # Windows  (Linux/macOS: source .venv/bin/activate)
pip install -r requirements.txt
python citizen_app.py
```
Then open:
- UOIS dashboard: http://127.0.0.1:5000/dashboard
- Citizen portal: http://127.0.0.1:5000/portal
- Forecast: http://127.0.0.1:5000/forecast

On Windows you can double-click `run_oasis.bat` instead.

> **Note:** The fine-tuned BERT weights (`model.safetensors`, 326 MB) and the full sensor datasets are not included because they exceed GitHub's file-size limit. Without the weights, the classifier endpoints report `model_not_loaded`. Every other module still works.

### Run the tests
```bash
python -m pytest tests -q
```

## 📁 Project Structure

```
├── citizen_app.py            # Flask server, citizen portal and REST API
├── oasis_city_system.html    # UOIS dashboard (city map, pillars, warnings, Decision Lab)
├── Output/dash_1.html        # Executive dashboard and complaints forecast (standalone)
├── simulator_service.py      # Decision Lab API (60-day simulator)
├── cost_engine.py            # Cost Engine
├── verification_service.py   # Verification Engine
├── oasis_franco.py           # Franco-Arabic text normalisation for the classifier
├── Moamen/                   # BERT classifier: notebooks, config and tokenizer
├── Ayat/                     # LightGBM forecasting and 60-day simulator
├── Datasets/                 # Synthetic city datasets (sample)
├── tests/                    # pytest suite
└── docs/                     # Integration plan, Decision Lab plan and report
```

## 👥 Team

This project was built by a team of trainees in the ACUD AI & Data Analysis training program.

| Member | Contribution |
|---|---|
| **Aisha Alsadani** ([@aishaalsadani](https://github.com/aishaalsadani)) | City Map, UI styling, and the Government & Citizen Services and Environment pillars |
| **Abdelrahman Gad** ([@AbdelGad0](https://github.com/AbdelGad0)) | UOIS AI Assistant, Citizen Portal with PII masking, Verification Engine (evidence analysis, decision rules and Random Forest model), and the Energy, Buildings & HVAC, Water and Waste pillars |
| **Aisha & Abdelrahman (joint work)** | Executive Dashboard and system integration (connecting the models, APIs and dashboards into one platform) |
| **Moamen** ([@moamen-essmat](https://github.com/moamen-essmat)) | BERT complaint classifier and Cost of Delay Engine |
| **Ayat** ([@ayatragab-ai](https://github.com/ayatragab-ai)) | Complaints forecasting, 60-day simulator, and the Mobility & Traffic and Public Safety pillars |
| **Aya** ([@ayaewais8-ux](https://github.com/ayaewais8-ux)) | Early-warning analysis |

---

*Synthetic data, for training purposes only. No real-city results or savings are claimed.*
