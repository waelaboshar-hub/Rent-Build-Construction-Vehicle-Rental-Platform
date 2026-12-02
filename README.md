# Rent & Build — Construction Vehicle Rental Platform

System architecture, UML modeling, and requirements engineering blueprint for an online B2B/B2C marketplace connecting heavy construction equipment owners with renters (SE201, Prince Sultan University).

## Problem & Solution
Construction vehicle owners often lack digital visibility and rely on physical storefronts, leading to underutilized equipment. **Rent & Build** centralizes listings, real-time availability, price comparison, direct messaging, and online booking into a single scalable web platform.

## Target Tech Stack & Architecture
Designed around a **3-Tier Client-Server (N-Tier) Architecture** to separate presentation, business logic, and data persistence:
* **Presentation Tier (Client):** React.js (Responsive web interface for Owner Dashboards and Renter Search/Booking portals)
* **Application / Business Logic Tier (Server):** Java Spring Boot (Authentication service, search & filter engine, booking conflict validation, messaging service)
* **Data Access Tier (Database):** MySQL (Relational storage for user profiles, vehicle catalogs, and booking transactions)

![3-Tier Architecture](images/architecture.png)

## Key Functional & Non-Functional Highlights
* **Double-Booking Prevention:** Atomic availability verification across overlapping date intervals before payment processing and booking confirmation.
* **Scalability & Performance:** Architected to scale horizontally to support **100,000+ visitors**, **1,000+ active equipment listings**, and a 2× peak concurrency surge.
* **High Availability & Security:** Targets **99% monthly uptime**, sub-7-minute outage recovery, encrypted data transmission, audit logging, and Role-Based Access Control (`OWNER`, `RENTER`, `ADMIN`).

## UML System Models
* **Use Case Diagram:** Interactions across Renter, Owner, and System Administrator roles.
  ![Use Case Diagram](images/use-case.png)
* **System Sequence Diagram:** End-to-end booking and payment gateway verification flow.
  ![Sequence Diagram](images/sequence.png)
* **Class Diagram:** Object-oriented domain schema (`User`, `Vehicle`, `Booking`, `Communicate`, `UserRole`).
  ![Class Diagram](images/class.png)
* **Activity Diagram:** Step-by-step renter search, availability check, cost calculation, and checkout workflow.
  ![Activity Diagram](images/activity.png)

## Repository Structure
```text
├── docs/
│   └── SE201_Rent_And_Build.pdf    # Complete Project Report
├── images/
│   ├── architecture.png            # 3-Tier Client-Server Diagram
│   ├── use-case.png                # UML Use Case Diagram
│   ├── sequence.png                # System Sequence Diagram
│   ├── class.png                   # UML Class Diagram
│   └── activity.png                # Booking Activity Diagram
└── README.md
