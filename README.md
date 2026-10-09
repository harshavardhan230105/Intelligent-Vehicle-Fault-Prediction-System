# 🚗 Intelligent Vehicle Fault Prediction System

## 📖 Overview

A web-based vehicle health dashboard that predicts likely vehicle faults from sensor readings using Google's Gemini AI. The dashboard displays live (simulated) sensor data, and on request, sends the current readings to Gemini, which returns the most likely fault, its severity, a diagnostic trouble code, and a recommended action.

The goal is to demonstrate **predictive maintenance**: spotting warning signs early so problems can be fixed before a breakdown.

---

## 🎯 Objectives

- Display vehicle sensor readings on a real-time dashboard
- Detect abnormal readings and predict the most likely fault using AI
- Give clear, actionable recommendations to the driver or mechanic
- Demonstrate how AI can support proactive maintenance

---

## ⚙️ How It Works

1. **Sensor simulation:** the app starts with normal values and updates six sensor readings every 2 seconds with small random changes.
2. **Fault simulation:** a *Simulate Fault* button injects abnormal readings (engine temperature 115°C, oil pressure 25 PSI, battery 11.9 V, tire pressure 26 PSI) for testing.
3. **AI prediction:** when the user clicks *Predict*, the current readings and the normal operating range of each sensor are sent to the Gemini API.
4. **Structured result:** Gemini returns a JSON response, enforced by a response schema, which is displayed in the prediction panel.

---

## 📊 Features

- 📟 Six live sensor cards: engine temperature, oil pressure, engine RPM, fuel level, battery voltage, tire pressure
- 📈 Live line chart of engine RPM
- ⚠️ Fault simulation for testing abnormal conditions
- 🤖 AI-based fault prediction with:
  - Predicted fault
  - Affected component
  - Severity (Low / Medium / High / Critical)
  - Confidence score (estimated by the AI)
  - Diagnostic Trouble Code (DTC), e.g. P0300
  - Recommendation for the driver or mechanic

---

## 🧠 AI Details

- **Model:** Google Gemini 2.5 Flash via the `@google/genai` SDK
- **Prompt:** includes normal operating ranges and current sensor values, and asks the model to identify the most critical issue, considering how readings relate to each other
- **Structured output:** a JSON response schema ensures every prediction has the same fields
- **Temperature:** 0.2, for more consistent and focused answers

---

## 🛠️ Tech Stack

- **Frontend:** React, TypeScript
- **Build tool:** Vite
- **Charts:** Recharts
- **AI:** Google Gemini API (`@google/genai`)

---

## 📁 Project Structure

```
├── App.tsx               # Main app: sensor simulation, prediction handling
├── index.tsx             # App entry point
├── index.html            # HTML page
├── types.ts              # Data types for vehicle data and predictions
├── components/
│   ├── Header.tsx        # App header
│   ├── Dashboard.tsx     # Sensor cards and RPM chart
│   ├── MetricCard.tsx    # Single sensor card
│   ├── PredictionPanel.tsx  # Predict / Simulate Fault buttons and results
│   └── icons.tsx         # Icons
├── services/
│   └── geminiService.ts  # Gemini API call, prompt, and response schema
├── vite.config.ts
├── tsconfig.json
└── package.json
```

---

## 🚀 Run Locally

**Prerequisite:** Node.js

1. Install dependencies:
```
   npm install
```
2. Create a `.env.local` file and add your Gemini API key:
```
   GEMINI_API_KEY=your_api_key_here
```
3. Start the app:
```
   npm run dev
```
4. Open `http://localhost:3000` in your browser.

---

## ⚠️ Limitations

- Sensor data is **simulated**, not collected from a real vehicle.
- No machine learning model is trained; predictions come from Gemini using a prompt.
- Accuracy has not been measured, as there is no labelled dataset. The confidence score is the AI's own estimate.
- The API key is used in the browser, which is not secure for production.
- AI responses may occasionally be incorrect, so predictions should support, not replace, a mechanic's diagnosis.

---

## 🔮 Future Improvements

- Connect real vehicle data through an OBD-II device
- Train and evaluate a machine learning model (e.g. Random Forest) on a real sensor dataset, with accuracy, precision, recall, and F1-score
- Add a backend server to keep the API key secure
- Store sensor history to detect trends over time
- Support monitoring multiple vehicles
