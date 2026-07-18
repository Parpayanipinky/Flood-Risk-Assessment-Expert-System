Flood Risk Assessment Expert System

An AI-powered Flood Risk Assessment Expert System developed in Python that predicts flood risk levels for selected districts in Pakistan using real-time weather data, **NDMA rainfall thresholds**, and an interactive Gradio web interface.

The system combines rule-based expert knowledge with live rainfall forecasts to help users understand potential flood risks and receive recommendations.

Features
Real-time rainfall forecast using the Open-Meteo API
Flood risk prediction for selected Pakistani districts
Risk classification (Low, Moderate, High, Extreme)
Professional data visualization with Matplotlib
Optional AI-generated flood explanation using Groq API
Interactive Gradio user interface
Uses NDMA rainfall thresholds as expert knowledge

Technologies Used

  Python
  Gradio
  Matplotlib
  Open-Meteo API
  Groq API
  Requests

 Project Structure

text
Flood-Risk-Expert-System/
│
├── flood_risk_expert_system.ipynb
├── README.md
└── requirements.txt
```
 How It Works

1. User selects a district.
2. The system fetches real-time rainfall data from the Open-Meteo API.
3. Rainfall values are compared with NDMA flood threshold rules.
4. A flood risk level is generated.
5. Graphs and recommendations are displayed.
6. (Optional) Groq AI provides a natural language explanation of the prediction.

Risk Levels

 Low Risk
 Moderate Risk
 High Risk
 Extreme Risk

Supported Districts

 Swat
 Dir
 Chitral
 Mansehra
 Gilgit
 Hunza

 Data Sources

 NDMA (National Disaster Management Authority)
 Open-Meteo Weather API

Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Flood-Risk-Expert-System.git


Install the required packages:

```bash
pip install -r requirements.txt


Run the notebook:

```bash
jupyter notebook flood_risk_expert_system.ipynb
```

 Output

The system provides:

 Current rainfall information
 Flood risk prediction
 Risk explanation
 Rainfall visualization graphs
 Safety recommendations


Future Improvements

 Support more districts across Pakistan
 SMS and email flood alerts
 Historical flood trend analysis
 Machine Learning-based prediction
 Mobile application integration


Author

Pinky Parpayani

- Python Developer
- Data Analyst
- AI/ML Enthusiast



License

This project is developed for educational and research purposes.
