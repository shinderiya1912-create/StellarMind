# 🔭 AI-Based Stellar Object Classification
**Savitribai Phule Pune University | M.Sc. Data Science 2026**
*Riya Shinde (DS25MS48) | Kunal Maid (DS25MS29) | Guide: Dr. Manisha Bharati*

---

## 📁 Folder Structure (Required)
```
your_project_folder/
├── stellar_app.py              ← Main Streamlit app
├── requirements.txt            ← Python dependencies
├── star_classification1.csv    ← Tabular SDSS dataset (you have this)
├── dataset/                    ← Astrophysical image dataset (from Kaggle)
│   ├── Galaxy/
│   ├── Star/
│   ├── Quasar/
│   ├── Black Hole/
│   └── Nebula/
└── stellar_cnn_model.h5        ← Auto-created after first CNN training
```

---

## 🚀 Setup & Run

### Step 1 — Install dependencies
```bash
pip install -r requirements.txt
```

### Step 2 — Download Image Dataset
1. Go to: https://www.kaggle.com/datasets/engeddy/astrophysical-objects-image-dataset
2. Download and extract into a folder named `dataset/` in the same directory as `stellar_app.py`

### Step 3 — Get a NASA API Key (free)
1. Visit: https://api.nasa.gov
2. Sign up for a free key
3. Open `stellar_app.py` and replace line:
   ```python
   NASA_API_KEY = "DEMO_KEY"
   ```
   with:
   ```python
   NASA_API_KEY = "your_actual_key_here"
   ```

### Step 4 — Run the App
```bash
streamlit run stellar_app.py
```

The app opens automatically at **http://localhost:8501**

---

## 🌟 Features

| Page | Features |
|------|----------|
| 🏠 Home | Overview, stats, mode selector, object gallery |
| 📊 Tabular Prediction | Input params → ML prediction → Confidence scores → SHAP analysis |
| 🖼️ Image Prediction | Upload image → CNN prediction → Confidence scores → Object info |
| 🔍 Explore More | Feature Exploration, Correlation Analysis, Feature Importance, NASA APOD, NASA Live News |

---

## 🤖 ML Models Used
| Model | Accuracy |
|-------|----------|
| Random Forest | **97.89%** ✅ Best |
| XGBoost | 97.68% |
| Decision Tree | 96.39% |
| Logistic Regression | 95.50% |

---

## 📦 Key Libraries
- **Streamlit** — Interactive web UI
- **scikit-learn** — ML models + preprocessing
- **XGBoost** — Gradient boosting classifier
- **SHAP** — Explainable AI
- **TensorFlow/Keras** — CNN image classification
- **Plotly / Matplotlib / Seaborn** — Visualizations
- **NASA APIs** — APOD & live space news

---

## ⚠️ Notes
- The CNN trains automatically the first time if the `dataset/` folder is present
- Trained CNN is saved as `stellar_cnn_model.h5` for instant loading on subsequent runs
- Without TensorFlow/dataset, image prediction runs in **demo/heuristic mode**
- Without `shap` library, a fallback SHAP-style chart is shown using model internals
- DEMO_KEY for NASA API is limited to 30 requests/hour; get your own free key for unlimited use
"# StellarMind" 
"# StellarMind" 
