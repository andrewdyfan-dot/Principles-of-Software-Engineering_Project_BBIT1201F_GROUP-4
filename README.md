💧 SafeWater SL

A Digital Public Good for Real-Time Water Point Monitoring in Sierra Leone

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![SDG 6](https://img.shields.io/badge/UN%20SDG-6%20Clean%20Water-0099C6)](https://sdgs.un.org/goals/goal6)
[![Node.js](https://img.shields.io/badge/Backend-Node.js%20%2F%20Express-339933)](https://nodejs.org)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL%20%2B%20PostGIS-336791)](https://www.postgresql.org)
[![Status](https://img.shields.io/badge/Status-Academic%20Project-orange)]()

About

SafeWater SL is a crowdsourced, real-time water-point monitoring platform built to serve the people of Sierra Leone. It enables citizens to locate the nearest safe public water points, report infrastructure failures with GPS and photo evidence, and receive automatic SMS alerts when nearby water sources become unsafe or are repaired.

The platform combines a React Native mobile app, a React.js web dashboard for Water Authority staff, an SMS notification service**, and a USSD fallback (dial 999#) to ensure that no citizen is excluded — regardless of their device or connectivity level.

SafeWater SL was developed as an academic project at Limkokwing University of Creative Technology, Sierra Leone Campus (Faculty of ICT), in direct support of the United Nations Sustainable Development Goals.

UN SDG Alignment

| Goal | Target | How SafeWater SL Helps |
|------|--------|------------------------|
| SDG 6 — Clean Water & Sanitation | 6.1 — Universal access to safe drinking water | Interactive map shows every safe water point in real time |
| SDG 6 — Clean Water & Sanitation | 6.b — Community participation | Citizens actively monitor and report on their own infrastructure 
SDG 3 — Good Health & Well-being Reduce waterborne disease Alerts steer citizens away from contaminated sources |
SDG 10— Reduced Inequalities | Inclusive access | USSD and offline mode serve the least-connected citizens |
SDG 11 — Sustainable Cities | Smart urban infrastructure | Real-time data supports Freetown City Council decision-making |
SDG 17 — Partnerships | Open-source collaboration | MIT License enables NGO and government adaptation |

Key Features

Interactive Water Point Map — colour-coded pins (Green = Safe, Red = Unsafe, Yellow = Under Repair, Grey = Unknown) powered by OpenStreetMap
Citizen Issue Reporting — submit reports with photo evidence and automatic GPS tagging
Health Worker Verification Workflow — verified reports trigger official status updates
Water Authority Dashboard — heatmap, repair assignment, and monthly SDG progress reports
SMS Alerts — automatic notifications to all users within 1 km of an affected water point via Africa's Talking API
USSD Fallback (999#)** — works on any Sierra Leone network with no smartphone or data required
Offline Map Mode — cached map tiles allow water point viewing without an internet connection
JWT Authentication — secure, role-based access for Citizens, Health Workers, Water Authority, and Admins

System Architecture

┌──────────────────────────────────────────────────────┐
│                  PRESENTATION LAYER                  │
│   React Native App   │   React.js Dashboard   │ USSD │
└──────────────────────────────────────────────────────┘
                           │  HTTPS REST API
┌──────────────────────────────────────────────────────┐
│                  APPLICATION LAYER                   │
│  API Gateway (Node.js / Express)                     │
│  ├── User Service        ├── WaterPoint Service      │
│  ├── Report Service      └── Notification Service    │
│                          (Africa's Talking SMS/USSD) │
└──────────────────────────────────────────────────────┘
                           │
┌──────────────────────────────────────────────────────┐
│                    DATA LAYER                        │
│  PostgreSQL + PostGIS  │  AWS S3  │  OpenStreetMap   │
└──────────────────────────────────────────────────────┘

Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Mobile Frontend | React Native | Android & iOS citizen/health-worker app |
| Web Dashboard | React.js | Water Authority management interface |
| Backend API | Node.js + Express.js | REST API and business logic |
| Database | PostgreSQL + PostGIS | Relational storage with GPS/geographic queries |
| Authentication | JWT + bcrypt | Stateless auth and password hashing |
| Maps | OpenStreetMap + Leaflet.js | Interactive, open-source map tiles |
| SMS / USSD | Africa's Talking API | Alerts and 999# fallback (Sierra Leone supported) |
| File Storage | AWS S3 | Report and water-point photo storage |
| Cloud Hosting | AWS | Server deployment and uptime |

Repository Structure
safewater-sl/
│
├── README.md                        ← You are here
├── LICENSE                          ← MIT License
│
├── docs/
│   ├── SafeWater_SL_Report.pdf      ← Full project report
│   ├── SDLC_Documentation.md        ← Agile SDLC phases
│   └── SDG_Alignment.md             ← Detailed SDG mapping
│
├── diagrams/
│   ├── use_case_diagram.png         ← Figure 1: Use Case Diagram
│   ├── class_diagram.png            ← Figure 2: UML Class Diagram
│   ├── architecture_diagram.png     ← Figure 3: System Architecture
│   ├── gantt_chart.png              ← Figure 4: Gantt Chart
│   └── network_diagram.png          ← Figure 5: PERT/CPM Network Diagram
│
├── prototype/
│   ├── screen_01_splash.png
│   ├── screen_02_register.png
│   ├── screen_03_login.png
│   ├── screen_04_map.png
│   ├── screen_05_water_point_detail.png
│   ├── screen_06_report_submission.png
│   ├── screen_07_health_worker.png
│   ├── screen_08_authority_dashboard.png
│   ├── screen_09_alerts.png
│   ├── screen_10_profile.png
│   └── figma_link.txt               ← Live Figma prototype share-link
│
└── src/
    └── backend/                     ← Node.js / Express / PostgreSQL API
        ├── server.js
        ├── package.json
        ├── .env.example
        ├── schema.sql
        ├── config/
        │   └── db.js
        ├── middleware/
        │   └── auth.js
        ├── controllers/
        │   ├── userController.js
        │   ├── waterPointController.js
        │   ├── reportController.js
        │   └── notificationController.js
        └── routes/
            ├── userRoutes.js
            ├── waterPointRoutes.js
            └── reportRoutes.js
Getting Started

Prerequisites

[Node.js](https://nodejs.org) v18 or later
[PostgreSQL](https://www.postgresql.org) with the [PostGIS](https://postgis.net/) extension
An [Africa's Talking](https://africastalking.com) account (for SMS/USSD; sandbox is free)
An [AWS](https://aws.amazon.com) account (for S3 photo storage)

Installation

bash
1. Clone the repository
git clone https://github.com/[your-username]/safewater-sl.git
cd safewater-sl/src/backend

2. Install dependencies
npm install

3. Set up the database
createdb safewater_sl
psql -d safewater_sl -f schema.sql

4. Configure environment variables
cp .env.example .env
Edit .env with your database credentials, JWT secret, and API keys

Environment Variables

Create a `.env` file in `src/backend/` based on `.env.example`:

env
PORT=5000
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=yourpassword
DB_NAME=safewater_sl
JWT_SECRET=your_jwt_secret_key
AT_USERNAME=sandbox
AT_API_KEY=your_africastalking_api_key

Running the Server

bash
Development mode (auto-restarts on file changes)
npm run dev

Production mode
npm start

The API will be available at `http://localhost:5000`.

API Endpoints

Users
Method, Endpoint, Description, Auth 
POST, `/api/users/register`, Register a new user, None 
POST, `/api/users/login, Login and receive JWT token, None

Water Points
Method, Endpoint, Description, Auth 
GET `/api/waterpoints/nearby?lat=&lng=&radiusKm=`, Get water points near a GPS location, None
PUT `/api/waterpoints/:id/status, Update a water point's status, Health Worker, Authority, Admin 

Reports
Method, Endpoint, Description, Auth 
POST | `/api/reports`, Submit a new issue report, Citizen (any role)
PUT | `/api/reports/:reportId/verify`, Verify a report and update water point status, Health Worker / Admin 

Testing with Postman

POST http://localhost:5000/api/users/register
Body: { "name": "John Kamara", "phone": "+23278000001", "password": "pass123", "role": "CITIZEN" }

POST http://localhost:5000/api/users/login
Body: { "phone": "+23278000001", "password": "pass123" }

GET http://localhost:5000/api/waterpoints/nearby?lat=8.4657&lng=-13.2317&radiusKm=2
Headers: Authorization: Bearer <your_token>

Figma Prototype

The interactive UI/UX prototype for SafeWater SL was designed in Figma across 10 screens covering all core user journeys.

https://www.figma.com/design/gEHPaaxnTFmRCFqKYJ9IJP/Untitled?node-id=0-1&t=XhRW6uvLz3KNrAyc-1

Screen | Description 
01 — Splash | Welcome screen with logo and tagline 
02 — Register | New user registration with role selection 
03 — Login | Phone/password login with USSD option 
04 — Map | Interactive colour-coded water point map 
05 — Water Point Detail | Status, location, history, and report button 
06 — Report Submission | GPS + photo issue reporting form 
07 — Health Worker | Report verification and test result upload 
08 — Authority Dashboard | Heatmap, repair assignment, SDG reports 
09 — Alerts | SMS and push notification history 
10 — Profile & Settings | User stats, offline mode, and account settings

User Roles

Role  Capabilities
Citizen, View map, find water points, submit reports, receive SMS alerts, use USSD *999#
Health Worker  All Citizen actions + verify reports, upload water test results 
Water Authority  View dashboard & heatmap, assign repair teams, update status, generate SDG reports
System Admin Manage all user accounts, approve Health Workers, monitor system 

Project Timeline

Sprint, Period, Focus 
Sprint, March 2026, Requirements gathering & analysis
Sprint 2, April 2026, Architecture & system design 
Sprint 3, May 2026, Prototype & backend development
Sprint 4, June – July 2026, Testing & deployment 

Critical Path: Requirements → SDLC Docs → Tech Stack → Architecture → Figma Prototype → Prototype Testing → Report Writing → Submission (21 weeks total)

SDG 6 Impact Targets

Indicator, Current State, SafeWater SL Target (2030)
Broken water points reported, ~20% (word of mouth), 90% (digital reporting) 
Average repair response time, 90 days, 14 days
Citizens with water access information, < 10%, 500,000+ registered users 
SDG 6.1 reporting accuracy  Manual estimates  Real-time verified data 

License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for full details.

SafeWater SL is committed to being a true Digital Public Good. The MIT License allows NGOs, government agencies, water utilities, and developers across Sierra Leone and Africa to freely use, adapt, and deploy this system for public benefit — with no cost and no restrictions, provided the original copyright notice is retained.

Third-party components (OpenStreetMap, PostGIS, Africa's Talking, React Native, Node.js, PostgreSQL, Roboto Font) are used under their respective open-source licenses as detailed in the [LICENSE](LICENSE) file.

Acknowledgements

WHO/UNICEF Joint Monitoring Programme — for water access data informing the problem statement
Freetown City Council & Guma Valley Water Company — for domain context
Africa's Talking — for providing a Sierra Leone-supported SMS/USSD gateway
OpenStreetMap contributors — for free, open geographic map data
Digital Public Goods Alliance — for the DPG Standard framework
Limkokwing University of Creative Technology, Sierra Leone Campus — Faculty of ICT

Author
1. Andrew John Dyfan - 905005589
2. Mohamed Benjamin Bangura - 905005880
3. Tommy-Choe Bachelle-Taylor - 905005851

Faculty of Information and Communication Technology
Limkokwing University of Creative Technology, Sierra Leone Campus
Module: Principles of Software Engineering - PORG102
Project Duration: March 2026 – July 2026
SafeWater SL — Safe Water for Every Sierra Leonean 💧
