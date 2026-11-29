# 🧭 WanderLoom — 3D AI Travel & Booking Super-App

> *“A journey of a thousand miles begins with a single step.”*

**WanderLoom** is a single-file, interactive 3D travel planning and OTA web application built for Indian and global travelers. It combines a multi-mode booking dock, personalized AI itinerary generation, a 3D-tilted interactive map workspace with offline tile caching, a Women & Family Safety Shield, and instant UPI group expense splitting for up to 25 travelers.

---

## ✨ Key Features

- **🗺️ 3D Interactive Map Studio**
  - Switch between **Dark 3D**, **Google Maps**, **Satellite**, and **Offline Map** layers.
  - Toggle **3D Perspective Tilt**, **App Mode**, and **Offline Map Pack** caching via `IndexedDB` for low-network zones.
  - Real-time road routing (OSRM) and one-click handoff to **Google Maps** and **Apple Maps**.

- **🚗 Multi-Mode Live Cost Estimator**
  - Compare live total and per-person trip costs across **Bike, EV, Car, Bus, Train, Flight, and All-Inclusive Packages**.
  - Mode-specific intelligence including **EV 20% SoC safe routing**, **Bike Ghat speed caps**, **IRCTC & AbhiBus sync**, and **Ola/Uber** last-mile transfers.

- **🎁 Tiered Holiday Packages**
  - Side-by-side comparison of **Basic**, **Medium**, and **High (Premium)** packages tailored to your chosen transport mode and group size.

- **👥 Group Planning & 1-Tap UPI Split (Up to 25 Travelers)**
  - Granular **Male, Female, and Child (50% fare)** counters with automatic room and vehicle scaling.
  - Special fare tiers (**Regular**, **Student -12%**, **Squad 25 -20%**), itemized per-person cost breakdown, **UPI payment deep links**, and clipboard copy for group sharing.

- **🛡️ Women & Family Safety Shield**
  - Automatically activates when female travelers are included (or toggled manually).
  - Highlights verified safe stays, Pink Cab / verified driver options, ladies train/bus quota alerts, live trip location sharing, and quick **1091 (Women Helpline)** & **112 (SOS)** links.

- **🤖 Personalized AI Trip Planner & Voice Guide**
  - 9-field personalized trip form covering destination, origin, dates, traveler count, budget tier, travel style, activities, stay preference, and transport.
  - Built-in **Voice AI Assistant** (Web Speech API) to switch modes, adjust group sizes, and navigate tabs hands-free.

- **🌍 Live Global Search & Flagship Presets**
  - Includes curated presets for **Goa**, **Hampi**, and **Leh-Ladakh**.
  - Search any destination worldwide to fetch real-time **coordinates (Nominatim)**, **live weather (Open-Meteo)**, **editorial summaries (Wikipedia)**, and **destination photos (Wikimedia Commons)**.

- **🏨 Stays, Rides & Food Integration**
  - Compare **OYO** and **Booking.com** stays side-by-side and add them directly to your trip budget.
  - Deep links to **Ola**, **Uber**, **Zomato**, and **Swiggy** for local exploration.

---

## 🛠️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Frontend** | HTML5, CSS3 (3D Transforms & Glassmorphism), Tailwind CSS (CDN), Vanilla JavaScript |
| **Mapping & Routing** | Leaflet.js, CARTO Dark, Esri World Imagery, OSRM Routing, Google Maps Embed |
| **APIs & Data** | OpenStreetMap Nominatim, Open-Meteo Weather API, Wikipedia REST API, Wikimedia Commons API |
| **Browser APIs** | IndexedDB (Offline Tile & Trip Cache), Web Speech API (Voice Recognition & Synthesis) |
| **Icons & Fonts** | Lucide Icons, Playfair Display, Plus Jakarta Sans |

---

## 🚀 Getting Started

No build tools or backend setup required.

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Sankeerth1226/Wanderloom.git](https://github.com/Sankeerth1226/Wanderloom.git)
   cd Wanderloom
