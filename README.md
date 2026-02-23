# eSC July Energy Demand Prediction
### Managing July Energy Demand Under a Warming Climate

**🔗 Live Shiny App:** [https://prasadshimpi.shinyapps.io/eSc_july_pred/](https://prasadshimpi.shinyapps.io/eSc_july_pred/)

---

## Project Overview

This project supports **eSC**, a residential electricity provider in South Carolina, in understanding and managing peak energy demand during July — the highest consumption month — under projected climate warming scenarios. Rather than defaulting to costly infrastructure expansion, a data-driven approach was taken using predictive modeling and scenario simulation.

---

## Business Questions

- What are the primary drivers of July energy usage for residential properties?
- How will a **+5°C temperature increase** affect hourly energy demand?
- Which households or regions contribute most to peak demand?
- What actions can eSC take to reduce peak load **without building new infrastructure**?

---

## Key Visualizations & Findings

### 📈 Hourly Energy Usage Over Time
Energy consumption follows a consistent daily cycle, peaking between **2 PM and 5 PM** driven by residential air conditioning during the hottest hours of the day.

### 🌡️ Dry Bulb Temperature vs Energy Usage
A clear upward trend confirms **temperature as the strongest driver** of residential electricity consumption in July.

### 🏠 Energy Usage by Home Size
Larger homes consume significantly more energy. Square footage is a key structural predictor, with homes over 2,000 sqft using nearly **2× the energy** of homes under 500 sqft.

### 📊 Scenario Comparison: Current vs +5°C
The +5°C simulation shows peak hourly demand increasing by **10–22%**, concentrated during afternoon hours. This could push grid infrastructure to or beyond capacity in vulnerable regions.

---

## Model Performance

| Model | RMSE (kWh) | R² |
|---|---|---|
| **Random Forest (Full)** | **0.4997** | **0.4780** ✅ |
| XGBoost (Full) | 0.5034 | 0.4699 |
| Linear Regression (Full) | 0.5825 | 0.2900 |

**Random Forest** was selected for its accuracy, robustness, and interpretability for non-technical stakeholders.

---

## Recommendations

- **Smart thermostats** to shift demand away from peak hours
- **Pre-cooling homes** in the morning before peak afternoon heat
- **Targeted retrofit programs** for large homes in high-usage zip codes

---

## Tech Stack
`R` · `R Shiny` · `Random Forest` · `XGBoost` · `ggplot2`
