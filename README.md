🌾🐘 EleGuard
Smart Elephant Intrusion Alert & Prediction System

Protecting Sri Lankan farmers — one alert at a time

📖 Overview

EleGuard is a smart mobile-based early warning system designed to help reduce human–elephant conflict in rural Sri Lanka.

The system detects elephant movement using seismic ground sensors placed around farmland boundaries and instantly alerts farmers through a mobile application built with React Native.

Since physical hardware was not used in this prototype stage, IoT behavior is simulated using Firebase to generate and stream real-time sensor data.

The goal is to provide a low-cost, scalable, and intelligent early warning system that protects both farmers and elephants.

😟 The Problem

Human–elephant conflict is a serious issue in rural Sri Lanka:

🌾 Crops are destroyed overnight
🏠 Homes and property are damaged
🧑‍🌾 Farmers face life-threatening situations
🐘 Elephants are harmed in retaliation

Traditional solutions like electric fences are expensive, unreliable, and not proactive.

EleGuard solves this by providing real-time early warnings before intrusion happens.

🔬 How It Works

Elephants create ground vibrations while walking. In a real-world system, geophone sensors would detect these signals.

In this project:

Sensor data is simulated using Firebase
Data is sent in real time to the backend
The system processes and classifies threat levels
Alerts are sent instantly to the mobile app
Simulated Elephant Movement
        ↓
Firebase Sensor Data Stream
        ↓
Spring Boot Backend Processing
        ↓
Threat Classification Engine
        ↓
React Native Mobile App Alert
🚨 Threat Level Classification
Level	Indicator	Meaning
🟡 LOW	Yellow	Elephant detected far from boundary
🟠 MEDIUM	Orange	Elephant approaching farmland
🔴 HIGH	Red	Elephant at or near boundary
✨ Features
📡 Real-time simulated IoT sensor data
🔔 Instant mobile alerts and notifications
📊 Threat level classification system
🗺️ Boundary-based monitoring system
📈 Movement prediction logic (prototype)
☁️ Firebase-based real-time data streaming
📱 Mobile app built with React Native
⚙️ Backend built with Spring Boot
🔐 Secure authentication using Spring Security
🧠 Role-based access control (ADMIN / USER)
🛠️ Tech Stack
📱 Frontend (Mobile App)
React Native
JavaScript / TypeScript
⚙️ Backend
Spring Boot
Spring Security
REST APIs
JWT Authentication
☁️ Real-Time & IoT Simulation
Firebase (Firestore / Realtime Database)
🗄️ Database
MongoDB / MySQL (depending on setup)
🔧 Tools
Git & GitHub
Postman (API testing)
🔌 IoT Simulation Approach

Instead of physical sensors, EleGuard uses a software-based IoT simulation system:

Firebase acts as the real-time data source
Sensor values are generated programmatically
Backend listens to changes in real time
Mobile app reacts instantly to updates

This allows rapid prototyping and testing before deploying actual hardware in the field.

📱 Mobile Application Features

The EleGuard mobile app allows farmers to:

📲 Receive real-time elephant alerts
📊 View threat levels instantly
🗺️ Monitor farm boundary status
🔔 Get push notifications
📡 Track simulated sensor activity
🎯 Project Goal

To create a smart, affordable, and scalable early warning system that helps:

Protect farmers’ livelihoods
Reduce human–elephant conflict
Prevent unnecessary harm to elephants
Provide real-time decision support
📚 Research Foundation

Inspired by academic research:

Wijayaraja et al.
Elephant Intrusion Detection Using Seismic Signals
IEEE Access, Vol. 13, 2025

🚀 Future Improvements
Real IoT hardware integration (geophone sensors)
AI-based movement prediction model
GPS-based elephant tracking
Offline SMS alert system
Cloud analytics dashboard
Edge computing for faster detection
🤝 Contributing
# Fork the repository

git clone <repo-url>

# Create branch
git checkout -b feature-name

# Commit changes
git commit -m "Add feature"

# Push
git push origin feature-name

Then create a Pull Request.

⭐ Support

If you believe in using technology to protect farmers and wildlife, please consider starring this project.

👨‍💻 Author

Built as a solo full-stack project using React Native, Spring Boot, and Firebase.

“If EleGuard protects even one farmer and one elephant, the project has succeeded.”