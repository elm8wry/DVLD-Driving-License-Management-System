# 🚗 DVLD — Driving & Vehicle License Department System

> A comprehensive desktop application for managing driving licenses, applicants, and related services — built to simulate a real-world government licensing department.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [License Classes](#license-classes)
- [Services](#services)
- [System Administration](#system-administration)
- [Database Schema Highlights](#database-schema-highlights)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Screenshots](#screenshots)
- [License](#license)

---

## Overview

The **DVLD System** is a full-featured management platform for a Driving & Vehicle License Department. It handles everything from issuing first-time licenses to renewing, replacing, and internationally extending driving permits — while enforcing age requirements, test prerequisites, and license validity rules.

---

## Features

### 🪪 Core Services
| # | Service | Fee |
|---|---------|-----|
| 1 | Issue First-Time License | $5 (application) + class fee |
| 2 | Re-Schedule a Failed Test | $5 + test fee |
| 3 | Renew Driving License | $10 |
| 4 | Replace Lost License | $20 |
| 5 | Replace Damaged License | $20 |
| 6 | Release Detained License | Varies (fine applies) |
| 7 | Issue International License | $20 |

### 🧪 Testing Pipeline (for First-Time Issuance)
All applicants must pass **three sequential tests** in order:

1. **Vision Test** — $10 fee. Failure requires rescheduling after vision correction.
2. **Theoretical (Written) Test** — $20 fee. Scored out of 100. Failure allows retake with fee.
3. **Practical Driving Test** — Fee varies by license class. Failure allows retake with fee.

### 🔐 Business Rules Enforced
- Applicants must meet the **minimum age** requirement per license class.
- A person **cannot hold two licenses of the same class**.
- A person **can hold licenses across multiple classes** (e.g., motorcycle + car).
- Applications of the same type cannot be duplicated if one is still active/pending.
- Detaining or releasing a license is fully tracked with date, reason, and fine.
- International licenses require a **valid, non-detained Class 3** local license.
- If an active international license exists, it is **automatically cancelled** upon issuing a new one.

---

## License Classes

| Class | Description | Min Age | Validity | Fee |
|-------|-------------|---------|----------|-----|
| 1 | Small Motorcycles | 18 | 5 years | $15 |
| 2 | Heavy Motorcycles | 21 | 5 years | $30 |
| 3 | Regular Car (Personal) | 18 | 10 years | $20 |
| 4 | Commercial (Taxi/Limo) | 21 | 10 years | $200 |
| 5 | Agricultural Vehicles | 21 | 10 years | $50 |
| 6 | Small/Medium Buses | 21 | 10 years | $250 |
| 7 | Trucks & Heavy Vehicles | 21 | 10 years | $300 |

---

## Services — Detailed Flow

### 1. First-Time License Issuance
- Applicant submits application → pays $5 fee.
- System validates: age eligibility, no duplicate class license exists.
- Applicant completes Vision → Theory → Practical tests in order.
- On success: license is issued with full details (number, photo, NID, name, DOB, class, issue date, expiry date, notes, issue type = **New**).
- Applicant is registered as an **official driver** in the system.

### 2. Re-Test Scheduling
- Linked to a previous failed test via its test ID.
- One pending appointment per test type — no duplicates allowed.
- Triggers a new application record linked to the original.

### 3. License Renewal
- Requires passing a new **Vision Test**.
- Old/expired license must be surrendered first.

### 4. Lost License Replacement
- License must **not** be detained.
- Old record is marked; new license issued with type = **Replacement (Lost)**.

### 5. Damaged License Replacement
- Damaged license must be physically surrendered.
- New license issued with type = **Replacement (Damaged)**.

### 6. Detain / Release License
- Detention records: license number, reason, fine amount, detention date.
- Release records: fine payment confirmation, release date.

### 7. International License
- Only available to valid **Class 3** license holders.
- License must be **active** and **not detained**.
- Duration is configurable in system settings.
- Previous international licenses are cancelled automatically; history is preserved.

---

## System Administration

| Module | Capabilities |
|--------|-------------|
| **Users** | Add, view, edit, delete, freeze accounts; assign permissions; link to a person record |
| **People** | Add, view, edit, delete; search by National ID; no duplicates allowed |
| **Applications** | Search by ID or National ID; filter by status (New / Cancelled / Completed); view fees |
| **Test Types** | View; edit fees only |
| **License Classes** | View; edit minimum age, validity period, and fees |
| **License Detention** | Detain a license with reason, fine, and date |

> 📝 **Audit Trail:** Every action in the system records the **user who performed it** and the **timestamp**.

---

## Database Schema Highlights

```
People          — Personal info (NID, full name, DOB, address, phone, email, nationality, photo)
Users           — System accounts linked to People records (username, password, permissions)
LicenseClasses  — 7 predefined classes (editable: min age, validity, fees)
Applications    — All service requests (linked to Person; tracks type, status, fees paid)
Tests           — Appointments per test type (linked to Application; tracks result, score, date)
Licenses        — Issued licenses (linked to Driver; tracks class, issue date, expiry, issue type)
Drivers         — Registered drivers (created upon first license issuance; unique per person)
Detentions      — License detention records (reason, fine, dates)
InternationalLicenses — Issued international licenses (all historical records kept)
```

---

## Tech Stack

- **Language:** C# (.NET 8.0)
- **UI Framework:** Windows Forms
- **Database:** SQL Server
- **Architecture:** 3-Tier (Data Access Layer, Business Logic Layer, Presentation Layer)
- **IDE & Tools:** Visual Studio 2022+, SQL Server Management Studio (SSMS)

---

## ⚙️ Setup & Deployment

Follow these steps to set up and run the DVLD application locally.

### Prerequisites

- Visual Studio 2022 or later
- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- The .NET Framework version required by the project

### 1. Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/elm8wry/DVLD-Driving-License-Management-System.git
```

### 2. Restore the Database

The repository includes a SQL Server database backup named `DVLD.bak`.

1. Open SQL Server Management Studio (SSMS).
2. Connect to your SQL Server instance.
3. Right-click **Databases** and select **Restore Database**.
4. Select **Device** as the backup source.
5. Browse and select the `DVLD.bak` file from the cloned repository.
6. Set the destination database name to `DVLD`.
7. Click **OK** to complete the restoration.

### 3. Configure the Database Connection

1. Open the project in Visual Studio.
2. Navigate to the Data Access Layer.
3. Open `clsDataAccessSettings.cs`.
4. Locate the `ConnectionString` property.
5. Update the server name to match your local SQL Server instance.

Example:

```csharp
public static string ConnectionString =
    "Server=YOUR_SERVER_NAME;Database=DVLD;Integrated Security=True;TrustServerCertificate=True;";
```

Replace `YOUR_SERVER_NAME` with your SQL Server instance name.

### 4. Build and Run the Application

1. Open `Driving License Management System.sln` in Visual Studio.
2. Locate the `DVLD` project in Solution Explorer.
3. Set it as the Startup Project.
4. Build the solution using `Ctrl + Shift + B`.
5. Run the application by pressing `F5`.

### 5. Login

UserName: ahmed / Password : 0000

---

## 📸 Screenshots

Explore the application's interface and main functionalities below.

| Dashboard | Add New Person | Manage People |
|-----------|--------------|---------------|
| ![dashboard](screenshots/dashboard.png) | ![issue](screenshots/add_new_person.png) | ![people](screenshots/manage_people.png) |

---

## License

This project was developed as part of a software engineering course project.  
© 2023 [ProgrammingAdvices.com](https://programmingadvices.com) — All rights reserved.
