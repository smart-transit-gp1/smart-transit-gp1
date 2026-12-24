# Smart Transport — AI-Powered Intercity Bus Platform

An intelligent, data-driven intercity bus management platform designed to replace static scheduling with **AI demand forecasting**, **dynamic fleet sizing**, **accessible senior-first seating**, **zero-waste pre-ordered refreshments**, and **real-time GPS tracking with dynamic ETA calculation**.

---

## Table of Contents

* [Overview](#overview)
* [Core Features](#core-features)
* [System Architecture](#system-architecture)
* [User Roles & Workflows](#user-roles--workflows)
* [Key Operational Timelines](#key-operational-timelines)
* [API Endpoints (Summary)](#api-endpoints-summary)
* [Evaluation & Reporting Metrics](#evaluation--reporting-metrics)
* [Future Enhancements](#future-enhancements)

---

## Overview

Traditional intercity bus operations rely on fixed schedules, manual seat allocation, and reactive dispatching—leading to underutilized buses, poor accessibility for elderly passengers, refreshment waste, and inaccurate arrival times.

**Smart Transport** solves these challenges by combining machine learning demand forecasting (XGBoost / Random Forest) with an event-driven backend and real-time WebSocket tracking.

---

## Core Features

1. **AI Demand Forecasting**

   * Predicts passenger demand as an interval (`[Low, Expected, High]`) using historical trips, bookings, and contextual features.
   * Models evaluated: **XGBoost** and **Random Forest** compared against historical average baselines using **Mean Absolute Error (MAE)**.

2. **Dynamic Fleet Sizing & Bay Assignment**

   * Automatically determines optimal bus size (small vs. large) and assigns terminal bays based on AI demand forecasts prior to departure.

3. **Accessible Senior-First Seat Allocation**

   * Guarantees door-adjacent priority seats (extra legroom: 30–40 cm) for elderly passengers first.
   * Matches remaining passengers to preferred seats (window, aisle, front).
   * Unused priority seats are held until the release window before departure, then opened to all passengers.

4. **Zero-Waste Pre-Ordered Refreshments**

   * Passengers pre-order dietary-labeled refreshments during booking.
   * Order cutoff freezes at **T-3 hours** to generate an exact **Pick List** by seat number.
   * Terminal staff scan passenger **QR codes** at boarding (`POST /deliver`) to verify hand-off and prevent waste.

5. **Real-Time GPS Tracking & ETA Alerts**

   * Drivers stream telemetry (`Lat, Lon, Speed`) every **5–10 seconds** while `In Transit`.
   * Backend invokes the AI Service to recalculate **Estimated Time of Arrival (ETA)** continuously.
   * Live pins, ETAs, approaching-stop alerts, and delay warnings are pushed to passengers via **WebSockets (WS)**.

---

## System Architecture

The platform follows a modular **6-layer architecture**:

| Layer | Component | Responsibility |
| :--- | :--- | :--- |
| **1. Presentation** | Mobile App / Web Portals | Role-based interfaces for Customers, Drivers, Company Staff, and Admins. |
| **2. Backend API** | FastAPI / Node.js | Orchestrator handling auth, business rules, seat allocation, and scheduling. |
| **3. Database** | Relational DB (PostgreSQL) | Stores users, buses, seat layouts, bookings, refreshment orders, and GPS logs. |
| **4. AI Service** | Python (`scikit-learn` / `XGBoost`) | Dedicated ML microservice for demand forecasting and ETA prediction. |
| **5. Real-Time Layer** | WebSockets (WS) | Bi-directional channel for pushing live GPS, ETAs, and alerts to clients. |
| **6. Payments** | Payment Gateway | Processes secure ticket and pre-ordered refreshment transactions. |

---

## User Roles & Workflows

### 1. Customer (Passenger)

* Search schedules (`GET /trips`), select seat preferences, and add dietary-labeled refreshments.
* Complete payment (`POST /bookings`) and receive confirmation + QR code.
* Connect via **WebSocket** during the trip to view live bus location, ETA, and delay/approach alerts.

### 2. Driver

* Start assigned trip (`POST /trip/start`) → status updates to `In Transit`.
* Stream GPS coordinates `(Lat, Lon, Speed)` every **5–10 seconds** (`POST /location`).
* End trip upon arrival (`POST /trip/end`) → status updates to `Completed`.

### 3. Company Staff (Terminal & Operations)

* Review automated AI fleet assignments and terminal bays at pre-departure checkpoints.
* Access the finalized refreshment **Pick List** (`GET /picklist`) after the **T-3h** cutoff.
* Scan passenger QR codes at boarding (`POST /deliver`) to mark refreshments as `Delivered`.

### 4. Admin

* Manage fleet, bus seat layouts (including priority seats), and routes (`POST /buses`).
* Maintain refreshment catalog and dietary tags (`PUT /menu_items`).
* Monitor system analytics and AI performance reports (`GET /reports/ai`).

---

## Key Operational Timelines

* **Booking Phase (Phase 1):** Passengers book tickets, submit seat preferences, and pre-order refreshments.
* **T-12h / T-6h / T-3h Checkpoints (Phase 2):**
  1. Backend fetches current bookings and historical data from Database.
  2. AI Service predicts demand interval `[Low, Mid, High]`.
  3. Backend internally decides **bus size**, **terminal bay**, and assigns **seats (Seniors First)**.
  4. At **T-3h**, refreshment orders freeze and the Pick List is finalized for terminal staff.
* **Live Trip (Phase 3):** Driver streams GPS every 5–10 seconds; AI updates ETA; Backend broadcasts live WS updates and logs locations.

---

## API Endpoints (Summary)

| Method | Endpoint | Role | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/trips` | Customer | Search available intercity trips and schedules. |
| `POST` | `/bookings` | Customer | Create booking, process payment, and reserve refreshments. |
| `POST` | `/trip/start` | Driver | Set trip status to `In Transit`. |
| `POST` | `/location` | Driver | Send live `(Lat, Lon, Speed)` telemetry. |
| `POST` | `/trip/end` | Driver | Set trip status to `Completed`. |
| `GET` | `/picklist` | Company Staff | Retrieve finalized refreshment totals and seat assignments. |
| `POST` | `/deliver` | Company Staff | Verify QR scan and mark refreshment order as `Delivered`. |
| `POST` | `/buses` | Admin | Register new bus, route, and priority seat layout (`201 Created`). |
| `PUT` | `/menu_items` | Admin | Update refreshment catalog and dietary tags (`200 OK`). |
| `GET` | `/reports/ai` | Admin | Retrieve forecast accuracy, occupancy, and waste metrics. |

---

## Evaluation & Reporting Metrics

The Admin reporting dashboard prioritizes **accuracy, accessibility, and zero-waste logistics**:

* **MAE (Mean Absolute Error):** Measures how closely predicted passenger counts match actual ridership.
* **Occupancy Rate:** Tracks seat utilization across dynamically sized buses.
* **Switch-Backs:** Counts how often a bus size decision changed between T-12h, T-6h, and T-3h checkpoints.
* **Waste Rate / Fulfillment Rate:** Monitors pre-ordered refreshments prepared vs. verified as delivered via QR scan.

---

## Future Enhancements

* Automated dynamic pricing linked to AI demand intervals.
* Multi-modal route integration and connecting-trip ETA synchronization.
* Push notifications via SMS/WhatsApp for passengers without active mobile data.