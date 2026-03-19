# gig_insurance
# 🛡 AI-Powered Insurance for India’s Gig Economy

## 📌 Overview

This project is an **AI-driven insurance platform** designed for gig workers such as delivery partners (Swiggy, Zomato, Amazon, etc.).

It helps protect their income from disruptions caused by:

* 🌧 Weather (Rain)
* 🌫 Air Pollution (AQI)
* 🚦 Traffic Conditions
* 📉 Demand Fluctuations

The system uses a **Machine Learning model** to predict risk and automatically determine insurance claims.

---

## 🎯 Problem Statement

Gig workers often lose **20–30% of their income** due to external conditions like:

* Heavy rainfall
* High pollution
* Low demand
* Traffic congestion

Traditional insurance systems are:

* ❌ Slow
* ❌ Paper-based
* ❌ Not designed for gig workers

---

## 💡 Solution

We built a **fully digital insurance system** with:

* AI-based risk prediction
* Instant policy application
* Automated claim approval
* Real-time environmental data integration

---

## 🚀 Features

### 🧾 1. Online Application Form

* Personal Details
* Employment Details
* Monthly Income

### 📲 2. OTP Verification

* Secure mobile verification
* Simulated OTP system (can integrate SMS API)

### 🪪 3. Digital KYC

* Upload Aadhaar & PAN
* Video KYC simulation

### 🏦 4. Bank Account Linking

* Account Number
* IFSC Code
* Bank Name

### 📊 5. AI Risk Prediction

* Uses ML model to classify:

  * LOW Risk
  * MEDIUM Risk
  * HIGH Risk

### 💰 6. Automated Claims

* Based on risk level:

  * LOW → No claim
  * MEDIUM → Partial claim
  * HIGH → Full claim

### 📜 7. Terms & Conditions

* Mandatory user agreement before submission

### 📈 8. Dashboard & History

* View applied policies
* View claim history

---

## 🛠 Tech Stack

### 🔹 Frontend

* Streamlit (Python UI Framework)

### 🔹 Backend

* Python

### 🔹 Database

* SQLite (Local Database)

### 🔹 Machine Learning

* Scikit-learn (Model.pkl)

### 🔹 APIs

* OpenWeather API (Real-time weather data)

---

## 🧠 How It Works

1. User registers & logs in
2. Fills insurance application form
3. Completes OTP verification
4. Uploads KYC documents
5. AI model predicts risk using:

   * Rainfall
   * AQI
   * Working hours
   * Distance
   * Demand
   * Traffic
6. Policy is generated
7. Claims are automatically approved based on risk

---

## 📂 Project Structure

```
gig-insurance-ai/
│
├── frontend/
│   └── app.py
│
├── backend/
│   └── auth.py
│
├── ai_models/
│   └── model.pkl
│
├── database.db
└── README.md
```

---

## ⚙️ Installation & Setup

### 🔹 Step 1: Clone the repository

```
git clone https://github.com/your-repo/gig-insurance-ai.git
cd gig-insurance-ai
```

### 🔹 Step 2: Install dependencies

```
pip install -r requirements.txt
```

### 🔹 Step 3: Run the application

```
streamlit run frontend/app.py
```

---

## 🔑 API Configuration

Update your OpenWeather API key in `app.py`:

```
API_KEY = "your_api_key_here"
```

---

## 📊 Sample Output

* Risk Prediction → HIGH / MEDIUM / LOW
* Claim Amount → ₹0 to ₹1000
* Policy stored in database

---

## 🎯 SDG Goals Mapped

* **SDG 1:** No Poverty
* **SDG 8:** Decent Work & Economic Growth
* **SDG 9:** Industry, Innovation, Infrastructure

---

## 🔮 Future Enhancements

* 📲 Real OTP via SMS API (Twilio)
* 🎥 Real Video KYC using OpenCV
* ☁️ Cloud deployment (AWS / GCP)
* 💳 Payment Gateway Integration
* 📊 Advanced analytics dashboard

---

## ⭐ Conclusion

This project provides a **smart, scalable, and automated insurance solution** for gig workers, ensuring financial protection using AI and real-time data.

---
