# MahidolGo

**Your commute, simplified.**

MahidolGo is an interactive prototype of a public transport companion app designed for students at Mahidol University International College (MUIC). It demonstrates how an integrated transit app can shift student commuter behavior from expensive private transport (Grab) to affordable public transport — analyzed through consumer choice theory.

Built as a single self-contained HTML file for a **Microeconomics (ECON 101) class presentation** at MUIC.

![MahidolGo](https://img.shields.io/badge/MahidolGo-Prototype-1E3A5F?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML-Single_File-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Status](https://img.shields.io/badge/Status-Demo-2ECC71?style=for-the-badge)

---

## What Is MahidolGo?

MahidolGo is a proposed iOS/Android app (funded via a ฿2,000/trimester fee in tuition, ~฿667/month) that gives MUIC students a seamless public transport experience for commuting between home (Bangkok / Salaya area) and the Salaya campus.

Students still pay per-trip fares (฿20–60). The app's value is making Bangkok's fragmented transit ecosystem feel like one integrated system — real-time info, route planning, and digital payments in one place.

**The economic argument:** MahidolGo + public transport costs **฿1,467–3,067/month** vs. **฿4,000–12,000/month** for Grab/taxi.

---

## Features

- **Home Dashboard** — Next-class reminders, pass status, daily spend tracker
- **Trip Planner** — Multi-modal route comparison (BTS, MRT, bus, minivan) with selectable origin/destination stops and a "Compare with Grab" toggle
- **Live Map** — Real OpenStreetMap with color-coded markers for BTS/MRT stations, bus stops, minivan hubs, and animated shuttle positions via Leaflet.js
- **Digital Wallet** — QR code pass, balance display, top-up modal, and transaction history
- **Schedule Integration** — Class-synced "leave by" reminders with live alerts
- **Community Ride Board** — Students post shared Grab rides for last-mile connections
- **Sustainability Tracker** — CO₂ savings, green streaks, and a leaderboard

---

## Demo

Open `mahidolgo.html` directly in any browser — no build step, no server, no dependencies to install.

The prototype renders inside a realistic iPhone frame (375×812px) centered on a dark background, designed to be projected in a classroom setting.

### Navigation

Use the **bottom tab bar** to switch between screens. Interactive elements include:

- Tappable route cards that expand to show step-by-step directions
- Dropdown stop selectors in the Trip Planner (BTS Siam, Asok, Chatuchak, MRT stations, Victory Monument, etc.)
- "Compare with Grab" toggle showing price difference
- Top-up modal in the Wallet screen
- Expandable transaction history
- Swap button to reverse origin/destination

---

## Tech Stack

- **HTML / CSS / JS** — Single file, no build tools
- **[Leaflet.js](https://leafletjs.com/)** — Interactive map with OpenStreetMap tiles (loaded via CDN)
- **[Font Awesome 6](https://fontawesome.com/)** — Icons (loaded via CDN)
- **[Google Fonts (Inter)](https://fonts.google.com/specimen/Inter)** — Typography (loaded via CDN)

---

## Design System

| Token | Value | Usage |
|-------|-------|-------|
| Primary Navy | `#1E3A5F` | Headers, nav, branding |
| Accent Gold | `#D4A843` | Highlights, Mahidol gold |
| Secondary Blue | `#4A90D9` | Interactive elements |
| Success Green | `#2ECC71` | Eco/sustainability |
| Warning Red | `#E74C3C` | Grab comparison costs |
| Background | `#F5F7FA` | Page background |
| Cards | `#FFFFFF` | Card surfaces |

Transport mode colors: BTS (green `#4CAF50`), MRT (purple `#7B1FA2`), BMTA Bus (orange `#FF9800`), Shuttles (green `#2ECC71`), Minivan (yellow `#FFC107`).

---

## Project Context

This prototype was built for a **Microeconomics** course at MUIC. It demonstrates how MahidolGo can shift student commuter behavior from expensive private transport to affordable public transport, analyzed through:

- **Budget constraints** — Monthly transport budgets with and without MahidolGo
- **Consumer choice theory** — Optimal allocation between transport modes
- **MRS (Marginal Rate of Substitution)** — Tradeoffs between time, cost, and convenience

---

## License

MIT — see [LICENSE](LICENSE).

---

Built with care for MUIC students and the Bangkok commute.
