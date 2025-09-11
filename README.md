
# 🌱 Smart Crop Planning Platform

_An intelligent crop recommendation and planning platform that combines soil analysis, seasonal cycles, and market demand with machine learning and explainable AI._

> 📝 **Note**: This project was developed as part of my **internship at Edunet Foundation**.

---

##  Table of Contents
- <a href="#overview">Overview</a>
- <a href="#Problem-Statement">Problem Statement</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#Core-Modules">Core Modules</a>
- <a href="#Features">Features</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#Project-Presentation">Project Presentation (PPT)</a>
- <a href="#future-enhancements">Future Enhancements</a>
- <a href="#Screenshots">Screenshots</a>
- <a href="#author--contact">Author & Contact</a>

---

<h2><a class="anchor" id="overview"></a>Overview</h2>

Smart crop planning platform is a **decision-support system** designed to help farmers, students, and agricultural planners choose the most suitable crops based on:
- Soil nutrients (Nitrogen, Phosphorus, Potassium, pH)
- Environmental parameters (Temperature, Humidity, Rainfall)
- Seasonal suitability (Kharif, Rabi, Summer, Annual crops)
- Market trends (price, demand, supply, profit potential)

It not only provides **crop recommendations** but also **clear explanations and visualizations**, making it an interactive, educational, and practical tool for precision agriculture.

---

<h2><a class="anchor" id="Problem-Statement"></a>Problem Statement</h2>

---

Farmers often struggle with:
- Choosing the right crop for their soil and season  
- Understanding how nutrient balance affects crop growth  
- Considering market demand and price fluctuations  
- Accessing clear and interpretable decision support  

---

This project addresses these challenges by integrating **Machine Learning (Random Forest)** with **rule-based logic** and **market analytics**.

---

<h2><a class="anchor" id="dataset"></a>Dataset</h2>

1. **Crop Data (`crop_data.csv`)**
   - Nutrient requirements (N, P, K, pH)
   - Climate preferences (temperature, humidity, rainfall)
   - Growing season and duration

2. **Market Data (`market_data.csv`)**
   - Price per kg
   - Demand & supply scores
   - Profitability indicators
   
---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

---

- **Python** (Pandas, NumPy, Scikit-learn, Joblib)
- **Streamlit** (interactive web UI)
- **Plotly & Matplotlib** (charts & gauges)
- **PIL (Pillow)** for image handling
- **Machine Learning**: Random Forest Classifier
- **Explainable AI**: Feature importance + rule-based explanations
- **Git & GitHub** for version control

---

<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```
Smart-Crop-Planning-Platform/
│
├── app.py # Main Streamlit application
├── crop_recommendation_model.py # Random Forest ML model
├── data_processor.py # Rule-based engine
├── explanation_generator.py # Human-readable explanations
├── market_trend_analyzer.py # Market price & trend analysis
│
├── data/
│ ├── crop_data.csv
│ └── market_data.csv
│
├── Presentation(PPT).pdf/
│
├── requirements.txt
└── README.md

```

<h2><a class="anchor" id="Core-Modules"></a>Core Modules</h2>

---

- **`CropRecommendationModel`** → Trains ML model on synthetic + real crop data and predicts best crops.
- **`DataProcessor`** → Scores crops based on soil compatibility and market suitability.
- **`MarketTrendAnalyzer`** → Generates price charts, demand/supply analysis, and profit potential.
- **`ExplanationGenerator`** → Produces personalized, easy-to-understand explanations for each recommendation.

---

<h2><a class="anchor" id="Features"></a>Features</h2>

---

- Interactive **sidebar inputs** (soil & environment parameters)
- Combined **ML + rule-based recommendations**
- **Gauge charts** for soil nutrients & pH
- **Bar charts** comparing top crops
- **Seasonal guidance** (Kharif, Rabi, Summer)
- **Market analysis** (prices, demand, profit potential)
- **Clear explanations** for why a crop is recommended
- **Recommendation history** for tracking past decisions

---

<h2><a class="anchor" id="how-to-run-this-project"></a>How to run this Project</h2>

1. Clone the repository:
```bash
git clone https://github.com/yourusername/virtual-crop-planner.git
cd virtual-crop-planner
```
2. Install dependencies:
```bash
pip install -r requirements.txt
```
3. Run the Streamlit app:
```bash
streamlit run app.py
```
---

<h2><a class="anchor" id="Project-Presentation"></a>Project Presentation (PPT)</h2>
---

Here’s the presentation prepared during my internship at **Edunet Foundation**:  

👉 [View Project Presentation (PDF)](Presentation(PPT).pdf)

---

<h2><a class="anchor" id="future-enhancements"></a>Future Enhancement</h2>

---

- **Integration with live weather APIs** – Fetch real-time weather (temperature, rainfall, wind) for accurate predictions.  
- **Real-time market data fetching** – Link with APIs for up-to-date crop prices and demand trends.  
- **Support for regional languages** – Provide multilingual UI for wider farmer adoption.  
- **Mobile-first optimized version** – Redesign layout for mobile devices and progressive web app use.  
- **Advanced ML models (XGBoost, LightGBM)** – Improve accuracy with modern ensemble learning methods.  

---

<h2><a class="anchor" id="Screenshots"></a>Screenshots</h2>

---

Smart-Crop-Planning-Platform/Images/Screenshot 2025-09-11 004557.png
Smart-Crop-Planning-Platform/Images/Screenshot 2025-09-11 004615.png
Smart-Crop-Planning-Platform/Images/Screenshot 2025-09-11 004635.png
Smart-Crop-Planning-Platform/Images/Screenshot 2025-09-11 004700.png

---

<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

 **DEEKSHANT RAHANGDALE**

📧 Email: deekshantrahangdale07@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/deekshant-rahangdale-563015256/)  

