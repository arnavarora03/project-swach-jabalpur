# Project Swachh — Jabalpur Smart Waste & Sanitation Platform

A civic-tech web application built for **Project 02: Waste Management & Sustainability (Jabalpur)** to tackle irregular garbage collection in markets and residential colonies (including Badanpur in Shakti Nagar), encourage responsible waste disposal, and bridge communication between citizens and municipal authorities.

## Key Features

1. **Command Dashboard & Role Switcher (`Citizen` / `Municipal Authority`)**
   - Live KPIs for active hotspots, collection efficiency, resolved complaints, and citizen Eco-Points.
   - Interactive Jabalpur waste breakdown & weekly collection trend charts.
2. **Garbage Hotspot Mapping (Jabalpur Wards & Markets)**
   - Interactive map centered on Jabalpur (Badanpur, Shakti Nagar, Ganjipura Market, Sadar Bazaar, Vijay Nagar, Madan Mahal, Napier Town, Ranjhi, Tilwara Ghat).
   - Filter by severity (`Critical`, `Irregular`, `Cleared`), inspect bin fill levels, report overflows, or dispatch pickup trucks.
   - Supports live **OpenStreetMap (Leaflet)** when online plus a built-in **Interactive Ward Schematic Map** that works 100% offline.
3. **Collection Route Optimization**
   - Priority-weighted nearest-neighbor route optimizer for Jabalpur collection vans.
   - Shows **Before vs. After** distance saved (km), fuel saved (L), time saved (min), and reorders stops so critical hotspots like Badanpur are cleared first.
4. **Citizen Complaint Tracking**
   - Submit complaints with ward/colony selection, category, urgency, and photo upload preview.
   - Live tracking IDs (`SWC-JBP-...`) with a 4-stage status timeline (`Submitted` -> `Assigned` -> `In Progress` -> `Resolved`) and Authority status controls.
5. **Smart Waste Classifier**
   - Searchable waste-sorting guide classifying items into **Wet/Organic**, **Dry/Recyclable**, **Hazardous/Sanitary**, and **E-Waste**, with disposal tips and one-click Eco-Point logging.
6. **Recycling Reward System**
   - Earn **Swachh Eco-Points** for logging recyclables and verified reports, redeem civic rewards, and track the Jabalpur Colony & Citizen Leaderboard.

## Tech Stack

- **HTML5 + CSS3 + Vanilla JavaScript (ES Modules / Zero Build Step)** — runs directly in any modern browser with zero installation required.
- **Leaflet.js + OpenStreetMap** (with automatic offline SVG fallback) for interactive Jabalpur mapping.
- **Browser `localStorage`** for persistent complaints, routes, and reward points across reloads.

## How to Run Locally

Option 1 (Simplest):
- Double-click `index.html` to open it in Chrome, Edge, or any modern browser.

Option 2 (Local Server):
- Open the folder in VS Code / Antigravity IDE and use Live Server, or run any static server in the folder.

## How to Push to GitHub

```bash
git init
git add .
git commit -m "Initial Project Swachh Jabalpur hackathon prototype"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

Once pushed, you can deploy for free on **GitHub Pages**, **Vercel**, or **Netlify** in seconds.
