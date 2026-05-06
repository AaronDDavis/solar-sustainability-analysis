# ☀️ Singapore Solar Energy Feasibility Analysis

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Analytics](https://img.shields.io/badge/Analytics-Predictive%20%26%20Prescriptive-orange?style=for-the-badge)
![Methods](https://img.shields.io/badge/Methods-Time%20Series%20%26%20Regression-blueviolet?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-Renewable%20Energy-green?style=for-the-badge)

> **Can Solar Energy Realistically Meet Singapore's Household Electricity Needs?**

**A comprehensive data analytics investigation into Singapore's renewable energy capacity, examining whether photovoltaic systems can achieve the nation's Green Plan 2030 and net-zero emissions by 2050 goals.**

This project integrates weather patterns, household consumption data, and solar generation capacity across **2005-2025** to quantify the energy gap, identify consumption drivers, and forecast break-even scenarios under climate change conditions.

---

## 📖 Table of Contents

- [Executive Summary](#-executive-summary)
- [Research Question](#-research-question)
- [Key Findings](#-key-findings)
- [Tech Stack](#️-tech-stack)
- [Data Pipeline Architecture](#-data-pipeline-architecture)
- [Analytical Framework](#-analytical-framework)
- [Methodology Deep-Dive](#-methodology-deep-dive)
- [Statistical Validation](#-statistical-validation)
- [Policy Recommendations](#-policy-recommendations)
- [Limitations & Future Work](#️-limitations--future-work)
- [How to Reproduce](#-how-to-reproduce)
- [Contact](#-contact)

---

## ✨ Executive Summary

### The Challenge

Singapore's tropical climate provides consistent solar irradiance averaging **4.8 kWh/m²/day**, yet the nation faces mounting pressure from:

- **31% increase** in household electricity consumption since 2005
- **Limited land area** (744 km²) constraining solar panel deployment
- **Rising temperatures** from climate change increasing cooling demand
- **Net-zero emissions target** by 2050 requiring rapid renewable adoption

### Our Analysis

Using **9 datasets** spanning meteorological records, energy consumption statistics, and solar installation capacity, we conducted a multi-phase investigation combining:

1. **Descriptive Analytics**: Time-series decomposition of seasonal patterns
2. **Diagnostic Analytics**: Root cause analysis of consumption spikes (COVID-19, El Niño)
3. **Predictive Analytics**: Linear regression forecasting with validation (RMSE: 132.24 GWh)
4. **Prescriptive Analytics**: Scenario modeling for policy intervention

---

## 🎯 Research Question

> **In the face of global warming, to what extent can photovoltaic energy meet Singapore's household energy consumption?**

### Sub-Questions

1. What is the current energy gap between solar generation and household demand?
2. How do weather patterns (temperature, rainfall) correlate with consumption?
3. Under current trends, when would solar output match household demand?
4. What interventions could accelerate energy self-sufficiency?

---

## 📊 Key Findings

| Metric | Value | Interpretation |
| :--- | :--- | :--- |
| **Current Energy Gap** | ~7,200 GWh (2025) | Solar meets only **8.3%** of household demand |
| **Break-Even Year (Baseline)** | **2144** | 119 years at current growth rates |
| **Break-Even Year (15% Reduction)** | **2099** | 50-year acceleration via efficiency measures |
| **Consumption Growth Rate** | +108 GWh/year | Linear trend with seasonal ±50 GWh variance |
| **Solar Growth Pattern** | Exponential (2008-2025) | Driven by policy (SolarNova, Green Plan 2030) |
| **Temperature-Energy Correlation** | r = 0.073, p = 0.22 | Weak but positive (33.6 kWh per 1°C rise) |
| **Rainfall-Energy Correlation** | r = -0.040, p = 0.50 | Weak negative (monsoon cooling effect) |

### 💡 Critical Insights

**Progress Made**: Energy gap narrowing since 2020 (8,000 → 7,200 GWh)  
**Major Challenge**: Solar growth unsustainable due to land scarcity  
**Reality Check**: Actual solar output 10-15% lower than ideal estimates  
**Opportunity**: 15% household efficiency gains = 50-year acceleration  

---

## 🛠️ Tech Stack

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Core Language** | Python 3.10+ | Data processing and analysis |
| **Data Manipulation** | pandas, numpy | Dataset aggregation and transformation |
| **Statistical Analysis** | scipy.stats, statsmodels | Correlation testing, time-series decomposition |
| **Machine Learning** | scikit-learn | Linear regression modeling |
| **Visualization** | matplotlib, seaborn | Charts and trend analysis |
| **Geospatial Analysis** | folium | Weather station coverage mapping |
| **APIs** | Data.gov.sg, NASA POWER | Weather and solar irradiance data |
| **Development** | Google Colab, Jupyter | Notebook-based workflow |

---

## 📁 Data Pipeline Architecture

### Phase 1: Data Collection & Profiling

**9 Datasets Sourced (2005-2025)**:

```bash
Weather Sources
├── DS3: Singapore Historical Climate (Meteorological Service)
│   └── 3 stations × daily readings (temperature, rainfall, wind)
└── DS4: Mean Monthly Sunshine Duration (1982-2026)

Energy Consumption Sources  
├── DS5: Average Electricity Consumption by Premise (SP Group)
├── DS6: Dwelling Type Consumption (Regional breakdown)
└── DS7: Household Counts by Dwelling Type (Demographics)

Solar Generation Sources
├── DS8: NASA POWER Solar Irradiance (kWh/m²/day)   -> Explored; supports viability argument
└── DS9: Grid-Connected PV Installed Capacity (Quarterly, 2008-2025)
```

**Profiling Checklist Applied**:

1. Data type consistency (numeric vs. categorical)
2. Missing value analysis (threshold: 5%)
3. Temporal coverage validation (overlap periods)
4. Spatial coverage (geospatial mapping)
5. Outlier detection (IQR method)
6. Format standardization (date formats, units)

<details>
<summary><h3 style='display:inline-block'>📋 Dataset Quality Assessment</h3></summary>

| Dataset | Rows | Coverage | Missing % |
| :--- | ---: | :--- | ---: |
| **DS3** (Weather) | 4,984 | 2022-2026 (daily) | 0% |
| **DS4** (Sunshine) | 530 | 1982-2026 (monthly) | 0% |
| **DS6** (Consumption) | 89,096 | 2005-2025 (monthly) | 1.23% |
| **DS7** (Demographics) | 9 × 44 | 1980-2025 (annual) | 0% |
| **DS9** (Solar Capacity) | 69 | 2008-2025 (quarterly) | 0% |

**Excluded Datasets**:

- DS1 (2h Weather Forecast): Real-time only, no historical data
- DS2 (4-day Forecast): Only 4 data points available

</details>

---

### Phase 2: Data Processing & Transformation

#### DP1: Solar Energy Output Estimation

```python
# Formula: Energy = Capacity × Sunshine Hours × Performance Ratio × Days
monthly_df["Total_Energy_MWh"] = (
    monthly_df["Total_Capacity_MW"] *      # Installed capacity
    monthly_df["mean_sunshine_hrs"] *      # Daily average sunshine
    monthly_df["days"] *                   # Days in month
    SOLAR_PERFORMANCE_RATIO                      # 0.85-0.9 for Singapore
)
```

**Key Transformations**:

1. **Quarterly → Monthly Conversion**: Interpolated solar capacity across quarters
2. **GWh Aggregation**: Summed monthly output to annual totals
3. **Performance Ratio**: Applied 0.85 (conservative Singapore estimate; range: 0.85–0.90)

#### DP2: Household Energy Consumption

```python
# Total Energy = Σ(Household Count × Avg Consumption × 12 months)
total_energy_annual = household_clean * dwellingEnergy_clean_annual
total_energy_GWh = total_energy_annual / 1_000_000
```

**Processing Steps**:

1. **Aggregation**: District-level → Singapore-wide monthly averages
2. **Dwelling Type Mapping**: 10 categories → 6 standardized types
3. **Scaling Factor**: 1.095× to align with national statistics (Statista)
4. **Validation**: RMSE 132.24 GWh against official figures

#### DP3: Weather-Energy Integration

```python
# Monthly weather aggregation from 3 meteorological stations
monthly_weather = all_weather_data.groupby('YearMonth').agg({
    'Mean Temperature (°C)': 'mean',
    'Daily Rainfall Total (mm)': 'sum',
    'Mean Wind Speed (km/h)': 'mean'
})

# Merge with consumption data
weather_energy = pd.merge(energy_copy, monthly_weather, on='YearMonth')
```

---

## 🔬 Analytical Framework

### Four-Layer Analysis Strategy

```bash
┌─────────────────────────────────────────────────────────┐
│ 1. DESCRIPTIVE ANALYTICS                                │
│ • Visualizations: Time-series plots, seasonal decompose │
│ • Metrics: Growth rates, consumption distributions      │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 2. DIAGNOSTIC ANALYTICS                                 │
│ • Root Cause Analysis: Fishbone diagrams, 5 Whys        │
│ • Event Correlation: COVID-19 spike (2021), El Niño     │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 3. PREDICTIVE ANALYTICS                                 │
│ • Linear Regression: 10-year forecasts (70/30 split)    │
│ • Validation: MSE, RMSE, percentage error (1.66%)       │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 4. PRESCRIPTIVE ANALYTICS                               │
│ • Scenario Modeling: Break-even year calculation        │
│ • Policy Recommendations: Efficiency vs. expansion      │
└─────────────────────────────────────────────────────────┘
```

---

## 📈 Methodology Deep-Dive

### 1. Time-Series Decomposition

**Objective**: Isolate trend, seasonal, and residual components of energy consumption.

**Implementation**:

```python
from statsmodels.tsa.seasonal import seasonal_decompose

decomposition = seasonal_decompose(
    series, 
    model="additive",  # Seasonal effects are constant magnitude
    period=12          # Monthly data
)
```

**Findings**:

| Component | Pattern | Interpretation |
| :--- | :--- | :--- |
| **Trend** | Linear upward (+108 GWh/year) | Driven by population, appliance adoption |
| **Seasonal** | Symmetrical peaks (May-July) | Cooling demand during hotter months |
| **Residual** | Spikes in 2011, 2021 | El Niño event, COVID-19 work-from-home |

---

### 2. Root Cause Analysis: Consumption Drivers

**Framework**: Fishbone Diagram + 5 Whys

#### <u> Identified Causal Factors </u>

**Human Behavior**:

- Work-from-home adoption post-COVID-19
- Increased comfort expectations (air conditioning usage)
- Appliance proliferation (smart devices, laptops)

**Technology**:

- Variable appliance efficiency across dwelling types
- Older buildings with poorer insulation
- Energy-intensive cooling systems (40% of residential load)

**Environmental**:

- Urban heat island effect (+2-4°C vs. rural areas)
- Rising global temperatures (climate change feedback loop)

**Events**:

- **2021 Spike**: COVID-19 lockdowns, mandatory work-from-home
- **2010 Spike**: El Niño (extreme temperatures)

---

### 3. Predictive Modeling: Linear Regression

**Model Selection Rationale**:

- Small dataset (21 years) → Linear regression more stable than ARIMA
- Interpretability: Coefficients represent policy-actionable growth rates
- ❌ ARIMA risk: Overfitting with limited data points

**Training Configuration**:

```python
# 70/30 chronological split (not random, to simulate forecasting)
split_index = int(len(X) * 0.7)
X_train = X[:split_index]  # 2005-2019
X_test = X[split_index:]   # 2020-2025

model = LinearRegression()
model.fit(X_train, y_train)

# Results
slope = 108.11 GWh/year
intercept = -210,622.29
```

**10-Year Forecast (2026-2035)**:

```python
future_years = np.arange(X.max()+1, X.max()+11).reshape(-1,1)
future_forecast = model.predict(future_years)

# Projected 2035 Consumption: ~9,200 GWh
```

---

### 4. Correlation Analysis: Weather vs. Energy

**Hypothesis**: Higher temperatures → increased air conditioning → higher consumption

**Statistical Test**: Pearson Correlation

```python
temp_corr, temp_pvalue = stats.pearsonr(
    clean_data['Avg_Temperature'],
    clean_data['Kwh Per Acc']
)

# Results
# r = 0.0728, p = 0.218 (not significant at α=0.05)
```

**Interpretation**:

- **Weak Correlation**: Unlike temperate regions, Singapore's year-round warmth means AC usage is baseline, not temperature-responsive
- **Practical Impact**: 1°C rise ≈ +33.6 kWh/account/month (~6.7% change)
- **Rainfall Effect**: Slight negative correlation (r = -0.040) due to natural cooling

---

## 🧪 Statistical Validation

### Model Performance Metrics

| Metric | Value | Threshold | Status |
| :--- | :--- | :--- | :--- |
| **RMSE (Scaled Data)** | 132.24 GWh | < 200 GWh | Pass |
| **Percentage Error** | 1.66% | < 5% | Pass |
| **Scaling Factor** | 1.095× | 1.0-1.2× | Realistic |
| **R² (Temperature)** | 0.005 | N/A | Weak predictor |

### Data Quality Checks

**Completeness**:

- No missing values after processing
- Temporal coverage: 2005-2025 (solar limited to 2008+)
- All dwelling types represented (except bungalows)

**Consistency**:

- National average comparison: Estimates within 5-10% of Statista benchmarks
- Trend alignment: Shape matches official consumption curves

**Plausibility**:

- Solar output < household demand (expected deficit)
- Seasonal patterns replicate year-over-year
- Event spikes (COVID-19) match historical records

---

## 💡 Policy Recommendations

### For Government Agencies (EMA, NEA, MSE)

#### <u>Short-Term (2025-2030)</u>

| Initiative | Target | Impact | Feasibility |
| :--- | :--- | :--- | :--- |
| **Aggressive Solar Expansion** | 870 MW → 3,000 MW | Offset ~35% demand growth | ⭐⭐⭐ |
| **Time-of-Use Pricing** | Peak rates (2-5 PM) | -10% peak demand | ⭐⭐⭐⭐ |
| **Cool Roof Mandates** | All new buildings | -15-20% cooling load | ⭐⭐⭐⭐⭐ |
| **Battery Storage Deployment** | 200 MWh capacity | Buffer monsoon dips | ⭐⭐⭐ |

#### <u> Long-Term (2030-2050) </u>

1. **Diversified Renewable Portfolio**
   - Regional power grids (Laos hydroelectric, Indonesia geothermal)
   - Tidal/wave energy R&D
   - Nuclear baseload consideration

2. **Climate-Adaptive Infrastructure**
   - Design for 35°C ambient (current: 32°C)
   - District cooling networks (reduce individual AC loads)
   - 30% tree cover target (-2-3°C urban heat island effect)

3. **Circular Economy Incentives**
   - Solar panel recycling (15-20 year lifespan)
   - Feed-in tariffs for household installations
   - Tax breaks for >50% roof coverage

---

### For Households

#### <u> Immediate Actions </u>

| Habit Change | Energy Savings | Difficulty |
| :--- | :--- | :--- |
| AC temperature 25°C (not 23°C) | ~10% | Easy |
| Close blinds during peak sun | ~5-8% | Easy |
| Replace with LED lighting | ~15% lighting load | Moderate |
| Inverter AC upgrades | ~20-30% | High (upfront cost) |

**Collective Impact**: If 50% of households adopt all measures → **2099 break-even** (vs. 2144 baseline)

---

## 🛠️ Limitations & Future Work

### Current Study Limitations

| Limitation | Impact | Mitigation Strategy |
| :--- | :--- | :--- |
| **Monthly Aggregation** | Masks daily peak demand | Future: Hourly data analysis (2-5 PM peaks) |
| **Ideal Solar Estimates** | Overestimates by 10-15% | Acknowledge as upper bound |
| **Household Sector Only** | Excludes 70% of total demand | Future: Commercial/industrial integration |
| **Linear Growth Assumption** | Underestimates climate acceleration | Future: IPCC scenario modeling (RCP 4.5, 8.5) |
| **Missing Dwelling Types** | Bungalows excluded (~10%) | Acceptable for trend analysis |

### Future Research Directions

1. **High-Resolution Analysis**
   - Hourly consumption patterns (identify peak cooling hours)
   - District-level spatial analysis (East/West/North/South)

2. **Technology Evolution**
   - Model next-gen solar panels (30% efficiency vs. current 20%)
   - Building-integrated PV (windows, facades)
   - Bifacial panels and solar tracking systems

3. **Climate Scenario Modeling**
   - IPCC projections (RCP 4.5: +1.5°C, RCP 8.5: +3°C by 2050)
   - Non-linear climate acceleration effects

4. **Multi-Sector Analysis**
   - EV adoption impact on grid demand
   - Data center proliferation (Singapore as tech hub)

---

## 💻 How to Reproduce

### ⚙️ Prerequisites

- Python 3.10+
- Google Collab or Jupyter Notebook
- Internet connection (for API data retrieval)

### 🚀 Setup & Execution

1. **Clone or download the notebook**:

   ```bash
   # If using Git
   git clone <repository-url>
   cd singapore-solar-analysis
   ```

2. **Run Jupyter Notebook**:
   - Run locally: `jupyter notebook solar_sustainability_analysis.ipynb`

3. **Install dependencies**:

   ```python
   pip install -r requirements.txt
   ```

4. **API Keys (if required)**:
   - Data.gov.sg: Copy `.env.example` to `.env` and add your API key:

     ```bash
     DATA_GOV_API_KEY=your_key_here
     ```

     Get a free key at [data.gov.sg](https://data.gov.sg)

   - NASA POWER: No authentication required

5. **Execute cells sequentially**:
   - Section 0: Notebook preparation (loads API key and config constants)
   - Section 2: Data profiling (automatic validation)
   - Section 3: Data processing (transformation pipeline)
   - Section 4: Analysis (visualizations + models)
   - Section 5: Results (infographics generation)

### 📊 Expected Outputs

- **Visualizations**: 15+ charts (time-series, decomposition, regression)
- **Statistical Reports**: Correlation matrices, RMSE validation
- **Infographic**: PNG file for stakeholder presentation

---

## 🎓 Learning Outcomes

Through this project, I developed proficiency in:

- **End-to-End Analytics**: Data sourcing → profiling → transformation → modeling → presentation
- **Statistical Rigor**: Hypothesis testing, correlation analysis, regression validation
- **Domain Expertise**: Renewable energy systems, climate science fundamentals
- **Policy Translation**: Converting technical findings into actionable recommendations
- **Data Ethics**: Privacy considerations in public dataset usage (PDPA compliance)

---

## 📚 Data Sources & Acknowledgments

**Primary Data Providers**:

- SP Group (Singapore Power)
- Energy Market Authority (EMA)
- Meteorological Service Singapore
- NASA POWER Project
- Singapore Department of Statistics

**Regulatory Framework**:

- Green Plan 2030 (Ministry of Sustainability and the Environment)
- Singapore Energy Statistics (Energy Market Authority)

**Data Usage**:  
All datasets are publicly available aggregated statistics. Individual household data is not accessed, ensuring compliance with Singapore's Personal Data Protection Act (PDPA).

---

## 🧾 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

You're welcome to use, modify, or build upon this analysis for educational or research purposes.

---

## 📬 Contact

**Email**: <aaronddavis001@gmail.com>  
**LinkedIn**: [aaron-daniel-davis](https://linkedin.com/in/aaron-daniel-davis)

---

## 👥 Project Info

**Project Authors**: Aaron Davis, Andrea Nicho Aruldass, Renee Teo Rui Ning

**Course**: SC3021 - Data Science Fundamentals  
**University**: Nanyang Technological University (NTU), Singapore  
**Year**: 2026

---

<div align="center">

**🌍 Contributing to Singapore's Net-Zero Future 🌱**

*"Energy security is not just about supply—it's about sustainable demand."*

</div>
