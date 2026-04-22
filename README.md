# Standard Client Report

> Enterprise reporting dashboard built for contract managers and executive leadership at a law firm — featuring interactive Highcharts drill-downs, real-time API data integration, and role-based access control. Presented live to the CAO and senior leadership team.

---

## 📋 Overview

The Standard Client Report is an internal web application built at **Linebarger Goggans Blair & Sampson, LLP** — one of the largest government-represented collection law firms in the United States. The application gives contract managers and executive leadership real-time visibility into their client portfolios, replacing manual reporting processes with an interactive, data-driven dashboard.

Built by a cross-functional team of four — **two backend developers, a senior front-end mentor, and myself as front-end developer** — I was responsible for the front-end UI, Highcharts integration, API consumption, and RBAC implementation on the client side, working closely with the backend team to define and consume RESTful endpoints.

---

## 🎯 Problem It Solved

Before this application, contract managers had limited real-time visibility into client account activity. Reporting was manual, time-consuming, and difficult to drill into at the account level. The Standard Client Report centralized this data into a single, interactive interface that leadership could use to make informed decisions in real time.

---

## ✨ Key Features

- **Interactive Highcharts drill-downs** — click into any data point to explore account-level detail, with tooltips and dynamic filtering
- **Real-time data via RESTful API** — the dashboard fetches live client data on load, ensuring decision-makers always see current information
- **Role-based access control (RBAC)** — different views and data access levels for contract managers vs. executive leadership, ensuring each user sees only what they need
- **Executive summary view** — high-level KPIs and portfolio-wide metrics designed for senior stakeholder presentations
- **Manager detail view** — granular client account data, activity timelines, and drill-down reporting for day-to-day operations
- **Responsive, professional UI** — built with Bootstrap for consistent, polished rendering across devices and screen sizes

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Front-End Framework | AngularJS |
| Data Visualization | Highcharts |
| UI / Styling | Bootstrap, CSS3, HTML5 |
| API Integration | RESTful API (real-time data) |
| Access Control | Role-Based Access Control (RBAC) |
| Language | JavaScript |

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────┐
│              Front-End (AngularJS)           │
│                                             │
│  ┌─────────────┐    ┌─────────────────────┐ │
│  │  RBAC Layer │    │  Highcharts Engine  │ │
│  │             │    │  - Drill-downs      │ │
│  │  Executive  │    │  - Tooltips         │ │
│  │  Manager    │    │  - Dynamic updates  │ │
│  └──────┬──────┘    └──────────┬──────────┘ │
│         │                      │            │
│         └──────────┬───────────┘            │
│                    │                        │
│           AngularJS Controllers             │
│           & Data Binding Layer              │
└────────────────────┬────────────────────────┘
                     │
                     ▼
        ┌────────────────────────┐
        │    RESTful API Layer   │
        │  (Backend / Database)  │
        └────────────────────────┘
```

---

## 👥 Who Uses It

| Role | Access Level | Primary Use |
|---|---|---|
| Executive Leadership (CAO, Directors) | Executive view — portfolio-wide KPIs and summary metrics | Strategic oversight and decision-making |
| Contract Managers | Manager view — full client account detail and drill-downs | Day-to-day portfolio management |

---

## 📊 Impact

- Delivered as a **team of 4** — collaborated with two backend developers and a senior front-end mentor throughout the full development lifecycle
- Presented live to the **Chief Administrative Officer (CAO) and senior leadership** — application demoed in a high-stakes, live environment with zero issues
- Reduced time-to-insight for contract managers by surfacing account data in one centralized, interactive interface
- RBAC implementation ensured clean data separation between executive and manager views without requiring separate applications

---

## 🔒 Note on Source Code

This application was built as an internal proprietary tool for Linebarger Goggans Blair & Sampson, LLP. The source code and client data are confidential and cannot be shared publicly. This repository serves as a **professional case study** documenting the architecture, features, and impact of the project.

A **mock demo version** using synthetic data is in development and will be linked here when complete.

---

## 👩‍💻 My Role

**Front-End Developer** — Team of 4 (2 backend developers · 1 senior front-end mentor · myself)

- Built the front-end UI using AngularJS and Bootstrap, working alongside a senior front-end mentor who provided guidance and code reviews throughout the project
- Architected the Highcharts integration — drill-down logic, tooltip configuration, and real-time data binding to API responses
- Implemented the client-side RBAC layer to serve role-appropriate views for executive and manager users
- Collaborated closely with the two backend developers to define RESTful API contracts and integrate live data endpoints into the front end
- Contributed to the live presentation of the finished application to the CAO and senior leadership team

---

## 📫 Contact

Built by **Sarah Halverson**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/sarahmhalverson)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:sarahmhalve@gmail.com)
