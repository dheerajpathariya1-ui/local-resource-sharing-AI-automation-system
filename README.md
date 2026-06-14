# 🚀 Local Resource Sharing & Emergency Response Automation System

---

## 🌍 Overview
This project is a **workflow-based automation system** built using **n8n** that enables fast coordination between users and volunteers during emergencies such as:

* 🩸 Blood requirement
* 🤝 Resource sharing
* 🚨 Disaster alerts
* 🧑‍🤝‍🧑 Volunteer coordination
* 🔍 Request tracking system

It automates the complete process using **Google Sheets, Gmail, and APIs**, reducing manual communication and improving response time.

---

## ⚠️ Problem Statement

In emergency situations, people often face:

* ⏳ Delay in finding donors or volunteers
* 📞 Manual coordination between users
* ❌ No centralized system for resource sharing
* 🔁 Duplicate requests and confusion
* 🚫 Lack of real-time tracking

This leads to slow and inefficient emergency response.

---

## 💡 Solution

We built an **automation-first emergency response system** that:

* 🔄 Automates request handling using workflows
* 🤝 Matches users with donors/volunteers
* 📩 Sends instant email notifications
* 🚨 Provides disaster risk alerts based on location
* 🔍 Tracks requests using unique tracking IDs
* 📊 Maintains structured data using Google Sheets

---

## 🏗️ System Architecture

```text id="arch1"
👤 User / Frontend
        │
        ▼
⚙️ n8n Automation Engine (Workflows)
        │
 ┌──────┼──────────┬───────────┬──────────────┐
 ▼      ▼          ▼           ▼              ▼
📊 Sheets  📩 Gmail  🌦️ Weather API  🔎 Tracking System  🤝 Matching Engine
```

---

## 🔄 Workflows

---

### 🩸 1. Blood Donor Workflow

* User submits blood request
* Data stored in Google Sheets
* System matches available blood donors
* 📩 Email notification sent to matched users

---

### 🤝 2. Resource Matching & Notify Workflow

* User submits resource requirement
* System fetches registered volunteers
* Matches based on location & availability
* 📩 Sends email to both user and volunteer

---

### 🧑‍🤝‍🧑 3. Become Volunteer Workflow

* Volunteer registers with available resources
* Data stored in Google Sheets
* ❌ Duplicate registration check applied
* 📩 Confirmation email sent after registration

---

### 🚨 4. Disaster Alert System

* User enters location
* 🌦️ Weather API fetches live environmental data
* System calculates risk level (Low / Medium / High)
* 📩 Sends alert notification based on severity

---

### 🔍 5. Track By ID Workflow

* User enters tracking ID
* System fetches request details from database
* 📊 Displays full status of request
* 📩 Sends email with tracking information

---

## ⚙️ Tech Stack

* ⚡ n8n (Workflow Automation Engine)
* 📊 Google Sheets (Database)
* 📩 Gmail API (Notifications)
* 🌦️ Weather API (Disaster Risk Detection)
* 🔗 Webhooks (Trigger System)

---

## ✨ Key Features

* ⚡ Fully automated emergency coordination system
* 🤝 Smart donor & volunteer matching
* 🚨 Real-time disaster alert system
* 🔍 Request tracking using unique IDs
* 📩 Instant email-based notifications
* 🧠 No heavy backend required (low-code architecture)
* 🔄 Scalable workflow-based system design

---

## 🌍 Real-World Impact

* Reduces emergency response time
* Eliminates manual coordination delays
* Improves volunteer utilization
* Provides structured disaster response
* Makes resource sharing faster and reliable

---

## 🚀 Future Improvements

* 🤖 AI-based intelligent matching system
* 📲 WhatsApp / SMS integration
* 🌐 Full frontend dashboard
* 📊 Analytics dashboard for NGOs
* 🧠 Smart disaster prediction model
* 🔔 Real-time push notification system

---

## 📌 Note

This project was built as a hackathon prototype focusing on:

> ⚡ Automation
> 🤝 Real-world emergency impact
> 🔗 Workflow orchestration using n8n
> 📡 System integration with APIs and cloud tools

---

## 🏁 Final Outcome

A fully automated emergency response system that connects people in need with donors and volunteers efficiently using workflow automation.

---

## 👨‍💻 Author

**Dheeraj Pathariya**
Aspiring Full Stack Developer | AI + Automation Enthusiast

# local-resource-sharing-AI-automation-system
AI-ready automation system for emergency resource sharing, donor matching, disaster alerts, and tracking using n8n workflows.
