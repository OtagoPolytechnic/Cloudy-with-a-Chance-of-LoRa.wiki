# 🌦️ Weather Station Project Overview  
**Live site:** [https://weather.op-bit.nz](https://weather.op-bit.nz)

The goal of this project is to build a weather station that fits the requirements set out by our lecturer. We are utilising [LoRaWAN and Internet of Things](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/IoT) to collect and send our sensor data to a system where it can be processed and shared.

---

## 📋 Weather Station Requirements

- **Public Access:**  
  Output from the weather station will be accessible via the internet. The Otago University Physics Department's weather station page can be used as inspiration.

- **Deployment Location:**  
  Live data will be collected from instrumentation hosted (likely) on the **roof of D-Block**. We'll need to determine how such devices can be reliably powered in this remote setup.

- **LoRaWAN Connectivity:**  
  We'll use the **LoRa network** accessible from **H Block** to transmit data "back to base".

- **Modular & Expandable:**  
  Hardware and software should be modular to support future upgrades. Others should be able to contribute to our network. The number and type of sensors can be scaled to improve data quality.

- **Standard Weather Metrics:**  
  We aim to include the following sensor data:
  - Temperature  
  - Humidity  
  - Air Pressure  
  - Wind Speed & Direction  
  - Webcam images of the surrounding area  

- **Support for Advanced/Non-conventional Sensors:**  
  We are also exploring:
  - Atmospheric electrical potential (field mill)  
  - Lightning/sferics and storm direction  
  - Solar radiation, UV, IR, and spectral components  
  - Sunshine hours, CO₂, and other gases  
  - Sky temperature  
  - Cloud/rain detection and more

- **Forecasting Capabilities:**  
  Implement basic forecasting through trend analysis and statistical methods, with potential applications of machine learning.

- **Clean Frontend Design:**  
  The site should be intuitive and responsive. Inspired by the principles of [Edward Tufte](https://en.wikipedia.org/wiki/Edward_Tufte), the interface should simplify complex data while enabling deeper exploration — and it must work well on mobile devices.

- **Open API:**  
  Provide an open, documented API so others can access, use, and build on our data.

- **Sourcable, Valid Data:**  
  All data must be backed by proper logs, sources, and traceability — from sensor capture to frontend display.

- **Mobile Usability:**  
  The frontend is optimized for mobile, tablet, and desktop platforms.

- **Well-Documented:**  
  The project is fully documented to help onboard contributors and support long-term OPS maintenance and growth.

---

## 🔗 Project Links and Resources

### 🌐 Website & Frontend
- [Live Site](https://weather.op-bit.nz)  
- [Website Design Plan](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Website-Design)  
- [Redesign Concepts](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Redesign-weather-website)  
- [Frontend Research](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Frontend-Research)  
- [Updated Weather Website Design Process](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Updated-Weather%E2%80%90website-design-process)

### 🧠 AI and Cloud Analysis
- [AI Model Prediction](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/AI-Model-Prediction)  
- [Cloud Analyzer](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Cloud-Analyzer)

### ⚙️ Hardware & Sensors
- [Hardware Overview](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Hardware)  
- [LoRa Learning Essentials](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/LoRa-Learning-Essentials)  
- [Feather Board Testing](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Testing-existing-Feather-boards)  
- [Weather Station Box Shopping List](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Weather-station-box-shopping-list)  
- [CO₂ Requirements](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/CO2-Requirements)  
- [Main Hardware Redesign Reference](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Weather-station-redesign)

### 🔧 Backend & System Infrastructure
- [Backend Overview](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Backend)  
- [Application Server](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Application-Server)  
- [Running Locally / Access Logins](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Access-Logins-Running-Locally)  
- [Database Server](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Database-Server)  
- [Docker Setup](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Docker)  
- [TTN Setup (The Things Network)](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/TTN-Setup)

---

## 👥 Who's It For?

- **Students / Developers:**  
  Want to contribute? Start with [Hardware](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Hardware) or [Frontend Research](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Frontend-Research).

- **OPS Support & Admins:**  
  Use the [Backend](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Backend) and [Docker](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Docker) documentation to maintain and expand the system.

- **End Users & Public Visitors:**  
  Browse the [live dashboard](https://weather.op-bit.nz) for real-time weather data, forecasts, and visual insights.

---

> 🛠️ *Built by Otago Polytechnic students — open, modular, and ready for the future.*  
> 📅 Last updated: June 2025
> Past Home Page Sorce : [Old Home Page · OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa Wiki](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Old-Home-Page)