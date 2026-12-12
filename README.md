# FindIt Campus — University Digital Lost & Found Portal

A campus-wide digital Lost & Found portal prototype designed for **REVA University** as a mini project for **Introduction to Design Thinking (`B26ME0102`)**. FindIt Campus centralizes reporting, discovery, custody routing, and staff-assisted recovery of misplaced belongings across academic blocks and common campus areas.

> **Prototype Note:** This repository documents the browser-based Design Thinking prototype and its proposed workflows. Production authentication, persistent database storage, live OCR processing, notification services, and server-side audit logging are planned for future implementation rather than already active in the prototype.

---

## Course & Project Metadata

* **Project Title:** FindIt Campus — University Digital Lost & Found Portal
* **Course:** Introduction to Design Thinking (`B26ME0102`)
* **Program:** 3st Semester B.Tech CSE (Section E), School of Computer Science and Engineering
* **Institution:** REVA University, Bengaluru
* **Academic Year:** 2026–2027
* **Faculty Guide:** Dr. Ashwin Kumar U M

---

## Team Members

| Name | SRN |
| :--- | :--- |
| Sai Sumanth | `R25EF234` |
| Sandeep Sathyaprakash Unni | `R25EF238` |
| Sahana Bagi | `R25EF231` |
| Shuba Shree G J | `R25EF258` |

---

## Key Features & Workflows

* **Role-Based Entry Points:** Separates **"I Lost Something"** and **"I Found Something"** actions, alongside a **Custody Desk** workflow for Lab Assistants and Office Staff.
* **Unified 3-Role Campus SSO Login (`@reva.edu.in`):** Supports Student, Faculty, and Custodian roles with institutional email domain validation (`@reva.edu.in`) and isolated per-role form memory.
* **Two-Tier Custody Routing:**
  * **Academic Blocks:** Directs found items to a designated nodal laboratory in the relevant block (e.g., Block 1 CSE Lab 1, Block 2 ECE Lab 201, Block 3 CAD/CAM Lab 102).
  * **Common / Outdoor Areas:** Directs items found near canteens, grounds, gates, or parking areas to the **Central Campus Lost & Found Office**.
* **Search, Filtering & Status Tracking:** Supports keyword search, category and custody drop-off filters, status tabs, and item cards showing category, item title, found location, holding desk, and logged time.
* **Watch Alerts:** Allows users to subscribe to keywords (such as `"Casio Calculator"` or `"Blue Backpack"`) to spot matching listings.
* **Privacy & Verification Concepts:** Demonstrates preview blurring for sensitive items (such as Student ID cards or USB drives), an OCR ID auto-match concept, Student SSO and Lab/Staff login forms, ownership checks with a **4-attempt limit**, and staff-verified physical handover before marking items **Returned & Closed**.


---

## Design Thinking Process

1. **Empathize:** Understand the friction faced by students who misplace essentials (calculators, ID cards, USB drives, earbud cases) and finders or staff managing informal handoffs.
2. **Define:** Frame core problems around fragmented item discovery, unclear drop-off points, privacy exposure, and unverified claims.
3. **Ideate:** Explore unified item listings, dedicated lost/found entry points, smart block-vs.-central custody suggestions, Watch Alerts, and staff verification checkpoints.
4. **Prototype:** Build an interactive browser-based interface covering landing, mode selection, item discovery dashboard, Watch Alerts, and student/staff login views.
5. **Test & Refine:** Validate screen clarity, navigation flow, custody routing logic, and sample scenarios.

---

## System & Logic Overview

### Core Modules & Components

| Module / Component | Role in Prototype |
| :--- | :--- |
| **Landing & Navigation** (`switchView()`) | Switches between home, lost-item view, found-item reporting, and the Custody Desk. |
| **Login & Access** (`handleLoginSubmit()`) | Handles Student SSO and Lab Assistant / Office Staff login flows. |
| **Custody Routing** (`evaluateLocationSuggestion()`) | Maps found locations to a designated block lab or the Central Campus Lost & Found Office. |
| **Found-Item Reporting** (`handleFoundWorkspaceSubmit()`) | Captures found item details and checks against Watch Alert keywords. |
| **Ownership Check** (`handleVerifyAnswer()`) | Evaluates claimant responses and enforces a 4-attempt verification limit. |
| **Handover & Closure** (`confirmStaffHandover()`) | Supports staff verification and updates item status to *Returned & Closed*. |

### Representative JavaScript Logic

* **REVA Email Validation:** Checks addresses against `reva.edu.in` (including subdomains).
* **Location-to-Custody Mapping:** Matches location keywords (such as `block 1` / `b1` / `cse block`) to designated labs, defaulting to the Central Campus Lost & Found Office.
* **Four-Attempt Ownership Verification:** Tracks remaining attempts per SRN, locks further attempts once exhausted, and approves matching responses.

  ## Running Locally

No build tools or external dependencies are required—the entire prototype runs in a single self-contained `index.html` file:

```bash
# Clone the repository
git clone [https://github.com/sai29-ui/FindIt-Campus.git](https://github.com/sai29-ui/FindIt-Campus.git)
cd FindIt-Campus

# Open index.html directly in any browser, or run a local server:
python -m http.server 8000
´´´
Then visit http://localhost:8000 in your browser.

---



