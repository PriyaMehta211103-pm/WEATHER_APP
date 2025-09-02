# This is Weather App 
<br>
# 🌦️ Advanced Weather App

An interactive **Streamlit** application that provides **current weather conditions, rain predictions, and a 5-day forecast** using the [OpenWeather API](https://openweathermap.org/api).  

It combines **real-time data, predictive rain analysis, and interactive charts** to give users a better understanding of upcoming weather trends.

---

## ✨ Features
- 🌍 Search weather by **city name**
- 🌡️ Current temperature, humidity, wind speed, and conditions
- 🌧️ **Rain prediction** based on weather description
- 📅 **5-Day Forecast** with daily averages
- 📈 Interactive **temperature trend chart** (Plotly)
- 🖥️ Built with **Streamlit, Plotly, Pandas, and Requests**

---

## 🚀 Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/PriyaMehta211103-pm/WEATHER_APP.git
cd <repo-name>
  

2.Create a virtual Environment(recommended)
python -m venv venv
venv\Scripts\activate     # On Windows
# OR
source venv/bin/activate  # On Mac/Linux

3.Install Dependencies
pip install -r requirements.txt
👉 If requirements.txt is missing, you can create one by running:

pip freeze > requirements.txt

4. Get your OpenWeather API Key

Sign up at OpenWeather

Copy your API key

Replace the placeholder in app.py:

API_KEY = "your_api_key_here"

5. Run the app
streamlit run app.py

📂 Project Structure
├── app.py              # Main Streamlit app
├── requirements.txt    # Python dependencies
├── README.md           # Documentation
└── .gitignore          # Ignored files/folders

🛠️ Tech Stack

Python
 🐍

Streamlit
 ⚡

Pandas
 📊

Plotly
 📈

Requests
 🔗

OpenWeather API
 🌍

📌 Future Enhancements

🌍 Detect weather using current location (geolocation)

⏱️ Show hourly forecast

🚨 Add severe weather alerts

☁️ Deploy app on Streamlit Cloud / Render / Heroku

👩‍💻 Author

Priya Mehta
B.Tech CSE | AI/ML & Full-Stack Enthusiast 🚀




---

