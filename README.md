[github_readme_repository_description (2).md](https://github.com/user-attachments/files/36025991/github_readme_repository_description.2.md)
# 🤝 Sahara

**Short GitHub Description (Copy & paste this into your GitHub "About" / Description box):**

> **Sahara** is a safety and elder-care platform connecting remote families, doctors, verified Personal Support Partners, and privacy-first Wi-Fi thermal movement sensors to keep senior citizens supported at home.

## 📖 Overview

**Sahara** is a safety and support platform for elderly people who live alone while their family lives far away. Instead of using cameras that invade privacy, it uses a smart Wi-Fi thermal sensor in the house to make sure the senior is moving around safely. If the sensor notices prolonged inactivity—or if the senior presses the big **Emergency SOS** button—the app immediately alerts their family.

Sahara connects **four key roles**—the Senior Patient, the Family Admin, the Doctor, and verified **Personal Support Partners**—into one unified, easy-to-use platform.

## 🔄 How Sahara Works (The Four Connections)

### 1. Wi-Fi Thermal Monitoring & Senior Patient Portal
* **Privacy-First Safety:** A Wi-Fi thermal detector monitors room movement patterns without cameras.
* **One-Tap Emergency SOS:** A large **NEED HELP** button immediately alerts the family admin and nearby Personal Support Partners.
* **Comprehensive Patient Profile:** Displays the senior's name, age, mobile number, current medical conditions/diseases, blood group, emergency contacts, and assigned personal doctor's details, alongside daily medicine reminders.

### 2. Family Member (Admin Control Center)
* **Admin Profile:** Stores the family member's name, relationship to the senior, mobile number, current city/location, and linked senior account details.
* **Live Safety & Medical Hub:** Check real-time thermal sensor activity (`Normal Activity` vs. `Inactivity Warning`) and read prescriptions/reports uploaded by the doctor.
* **Hire Personal Support Partners:** Dispatch verified local partners for wellness checks, medicine delivery, or hospital accompaniment, and manage payouts via the Family Care Wallet.

### 3. Doctor (Clinical & Diagnostic Portal)
* **Detailed Doctor Profile:** Displays the doctor's full name, age, medical degrees/qualifications (e.g., MBBS, MD), hospital/clinic affiliation, mobile number, and clinic address.
* **Digital Report Sync:** Upload lab reports, ECGs, and medication instructions that immediately sync to both the Senior Patient and Family Admin dashboards.

### 4. Personal Support Partner (Verified Local Caregivers)
* **Trusted Partner Profile & Verification:** Every Personal Support Partner has a transparent profile displaying:
  * **Basic Details:** Full name, mobile number, and residential address.
  * **Company-Verified Documents:** Verification checkmarks (`✓ Submitted & Verified by Sahara`) for both **Aadhaar Card** and **Character Certificate**—proving identity documents are securely held by the company without exposing sensitive ID photos publicly.
  * **Track Record:** Average service rating (e.g., `4.9 ★`), total number of senior patients served, and total earnings balance.
* **Task Assistance & Payouts:** Browse nearby family requests, accept tasks, assist seniors, and withdraw earned payouts.

## 🛠️ Tech Stack

* **Frontend:** HTML5, Tailwind CSS, Font Awesome Icons
* **Interactivity:** Vanilla JavaScript (ES6+)
* **Database Schema:** Structured for Google Sheets / Firebase (`Users`, `Medical_Reports`, `Support_Tasks`, `Sensor_Alerts`)
* **IoT Hardware Ready:** Compatible with ESP32 + Thermal/mmWave Presence Sensors (AMG8833 / LD2410) via HTTP Webhooks

## 🚀 Getting Started & Deployment on GitHub

1. **Upload Files:** Upload `index.html` and `README.md` to the root folder of your public GitHub repository.
2. **Run Locally:** Open `index.html` in any web browser and use the **"Viewing as"** selector at the top right to switch between **Senior Patient**, **Family Member (Admin)**, **Doctor**, and **Personal Support Partner**.
3. **Publish Live for Free:** Connect your GitHub repository to **Vercel**, **Netlify**, or **GitHub Pages** to generate a live web link accessible from any mobile phone or computer.
