📊 Centralized Annual Report Portal
A web‑based platform for educational institutions to automate academic data management, generate annual reports, and monitor student performance in real time.

🚀 Overview
Educational institutions generate massive amounts of academic data—student marks, certificates, department records, and accreditation documents. However, most still rely on spreadsheets, paper files, and emails, leading to data fragmentation, manual errors, and weeks of report compilation.

This project provides a centralized, role‑based web portal that:

Consolidates academic data into a single source of truth

Automates annual report generation (PDF/Excel) – from weeks to minutes

Sends real‑time low‑grade alerts (marks below 40) to faculty

Enables students to view marks and upload certificates

Offers branch‑wise analytics with interactive bar charts for administrators

✨ Features
Role‑Based Dashboards

Student – View marks, upload certificates

Faculty – Low‑grade alerts, certificate submission status

HOD – Verify and approve departmental data

Admin – Branch‑wise pass/fail stats, charts, automated reports

Secure Authentication – JWT + bcrypt password hashing

Automated Reporting – One‑click PDF generation ready for NAAC/NBA

Visual Analytics – Interactive charts built with Chart.js

Lightweight & Open Source – No licensing costs, runs on any Node.js environment

🛠️ Tech Stack
Component	Technology
Backend	Node.js + Express.js
Frontend	HTML5, CSS3, JavaScript (ES6)
Charts	Chart.js
Authentication	JSON Web Tokens (JWT), bcrypt
Database	In‑memory (prototype) / MySQL (planned)
Version Control	Git + GitHub
📋 Prerequisites
Before you begin, ensure you have the following installed:

Node.js (v18 or higher)

npm (comes with Node.js)

Git (optional, for cloning)

A modern web browser (Chrome, Firefox, Edge)

VS Code or any code editor (optional)

🔧 Installation & Setup
1. Clone the Repository
bash
git clone https://github.com/Aishwaryasathyanarayana/annual-report-portal.git
cd annual-report-portal
2. Install Backend Dependencies
bash
cd backend
npm install
This installs express, cors, jsonwebtoken, bcryptjs, and other required packages.

3. Start the Backend Server
bash
node server.js
You should see:

text
Server running on port 5000
Keep this terminal running – the frontend needs this backend to work.

4. Open the Frontend
You can serve the frontend files using any static server. The simplest way is:

Using VS Code Live Server (recommended)
Right‑click index.html in the frontend/ folder and choose Open with Live Server.

Using Python’s built‑in HTTP server

bash
cd frontend
python -m http.server 8080
Then visit http://localhost:8080 in your browser.

Double‑click index.html – works but may cause CORS issues; use Live Server instead.

🔑 Demo Credentials
Use these pre‑configured accounts to explore the system:

Role	Email	Password
Student	student@vce.edu	student123
Faculty	faculty@vce.edu	faculty123
Admin	admin@vce.edu	admin123
All student credentials share the same email/password for demo purposes. In production, each user would have unique credentials.

📁 Project Structure
text
annual-report-portal/
├── backend/
│   ├── data.js           # In‑memory mock database
│   ├── server.js         # Express server with API endpoints
│   └── package.json
├── frontend/
│   ├── index.html        # Login page
│   ├── student.html      # Student dashboard
│   ├── faculty.html      # Faculty dashboard
│   ├── admin.html        # Admin dashboard
│   └── style.css         # Shared styles
├── Pictures/             # Screenshots (for documentation)
└── README.md             # This file
🧪 How to Test
Login using the demo credentials above.

Student Dashboard – View marks, upload a sample certificate (mock).

Faculty Dashboard – See the list of students with marks below 40 and certificate submission status.

Admin Dashboard – View branch‑wise pass percentages and an interactive bar chart.

All data is stored in memory – changes will be lost when the backend restarts. For persistent storage, replace the in‑memory arrays with MySQL.

🐛 Troubleshooting
Error	Solution
Cannot find module 'express'	Run npm install inside the backend/ folder.
Port 5000 already in use	Change the port in server.js and update fetch URLs in frontend files.
CORS error	Use Live Server or ensure the backend has cors() enabled (we do).
Invalid credentials	Check the email/password – they are case‑sensitive.
Repository not found (git push)	Create the repository on GitHub first, then add the remote.
🚀 Future Enhancements
Persistent database (MySQL / PostgreSQL)

AI‑based student performance prediction

Mobile app (React Native / Flutter)

Email / SMS notifications for low‑grade alerts

Multi‑college support (SaaS model)

📄 License
This project is open‑source and available under the MIT License.
