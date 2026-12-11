# FindIt Campus — University Digital Lost & Found Portal

A campus-wide digital Lost & Found portal prototype designed for **REVA University** as a mini project for **Introduction to Design Thinking (`B26ME0102`)**[span_0](start_span)[span_0](end_span). FindIt Campus centralizes reporting, discovery, custody routing, and staff-assisted recovery of misplaced belongings across academic blocks and common campus areas[span_1](start_span)[span_1](end_span).

> **Prototype Note:** This repository documents the browser-based Design Thinking prototype and its proposed workflows[span_2](start_span)[span_2](end_span). Production authentication, persistent database storage, live OCR processing, notification services, and server-side audit logging are planned for future implementation rather than already active in the prototype[span_3](start_span)[span_3](end_span).

---

## Course & Project Metadata

* **Project Title:** FindIt Campus — University Digital Lost & Found Portal[span_4](start_span)[span_4](end_span)
* **Course:** Introduction to Design Thinking (`B26ME0102`)[span_5](start_span)[span_5](end_span)
* **Program:** 1st Semester B.Tech CSE (Section A), School of Computer Science and Engineering[span_6](start_span)[span_6](end_span)
* **Institution:** REVA University, Bengaluru[span_7](start_span)[span_7](end_span)
* **Academic Year:** 2026–2027[span_8](start_span)[span_8](end_span)
* **Faculty Guide:** Dr. Ashwin Kumar U M[span_9](start_span)[span_9](end_span)
* **Shared Prototype:** [FindIt Campus v2.0](https://share.gemini.google/cFGOKu3IHjFG)[span_10](start_span)[span_10](end_span)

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

* **Role-Based Entry Points:** Separates **"I Lost Something"** and **"I Found Something"** actions, alongside a **Custody Desk** workflow for Lab Assistants and Office Staff[span_11](start_span)[span_11](end_span).
* **Two-Tier Custody Routing:**
  * **Academic Blocks:** Directs found items to a designated nodal laboratory in the relevant block (e.g., Block 1 CSE Lab 1, Block 2 ECE Lab 201, Block 3 CAD/CAM Lab 102)[span_12](start_span)[span_12](end_span).
  * **Common / Outdoor Areas:** Directs items found near canteens, grounds, gates, or parking areas to the **Central Campus Lost & Found Office**[span_13](start_span)[span_13](end_span).
* **Search, Filtering & Status Tracking:** Supports keyword search, category and custody drop-off filters, status tabs, and item cards showing category, item title, found location, holding desk, and logged time[span_14](start_span)[span_14](end_span).
* **Watch Alerts:** Allows users to subscribe to keywords (such as `"Casio Calculator"` or `"Blue Backpack"`) to spot matching listings[span_15](start_span)[span_15](end_span).
* **Privacy & Verification Concepts:** Demonstrates preview blurring for sensitive items (such as Student ID cards or USB drives), an OCR ID auto-match concept, Student SSO and Lab/Staff login forms, ownership checks with a **4-attempt limit**, and staff-verified physical handover before marking items **Returned & Closed**[span_16](start_span)[span_16](end_span).

---

## Design Thinking Process

1. **Empathize:** Understand the friction faced by students who misplace essentials (calculators, ID cards, USB drives, earbud cases) and finders or staff managing informal handoffs[span_17](start_span)[span_17](end_span).
2. **Define:** Frame core problems around fragmented item discovery, unclear drop-off points, privacy exposure, and unverified claims[span_18](start_span)[span_18](end_span).
3. **Ideate:** Explore unified item listings, dedicated lost/found entry points, smart block-vs.-central custody suggestions, Watch Alerts, and staff verification checkpoints[span_19](start_span)[span_19](end_span).
4. **Prototype:** Build an interactive browser-based interface covering landing, mode selection, item discovery dashboard, Watch Alerts, and student/staff login views[span_20](start_span)[span_20](end_span).
5. **Test & Refine:** Validate screen clarity, navigation flow, custody routing logic, and sample scenarios[span_21](start_span)[span_21](end_span).

---

## System & Logic Overview

### Core Modules & Components

| Module / Component | Role in Prototype |
| :--- | :--- |
| **Landing & Navigation** (`switchView()`) | Switches between home, lost-item view, found-item reporting, and the Custody Desk[span_22](start_span)[span_22](end_span). |
| **Login & Access** (`handleLoginSubmit()`) | Handles Student SSO and Lab Assistant / Office Staff login flows[span_23](start_span)[span_23](end_span). |
| **Custody Routing** (`evaluateLocationSuggestion()`) | Maps found locations to a designated block lab or the Central Campus Lost & Found Office[span_24](start_span)[span_24](end_span). |
| **Found-Item Reporting** (`handleFoundWorkspaceSubmit()`) | Captures found item details and checks against Watch Alert keywords[span_25](start_span)[span_25](end_span). |
| **Ownership Check** (`handleVerifyAnswer()`) | Evaluates claimant responses and enforces a 4-attempt verification limit[span_26](start_span)[span_26](end_span). |
| **Handover & Closure** (`confirmStaffHandover()`) | Supports staff verification and updates item status to *Returned & Closed*[span_27](start_span)[span_27](end_span). |

### Representative JavaScript Logic

* **REVA Email Validation:** Checks addresses against `reva.edu.in` (including subdomains)[span_28](start_span)[span_28](end_span).
* **Location-to-Custody Mapping:** Matches location keywords (such as `block 1` / `b1` / `cse block`) to designated labs, defaulting to the Central Campus Lost & Found Office[span_29](start_span)[span_29](end_span).
* **Four-Attempt Ownership Verification:** Tracks remaining attempts per SRN, locks further attempts once exhausted, and approves matching responses[span_30](start_span)[span_30](end_span).

---

## Running Locally (Static Preview)

If you have the static HTML, CSS, and JavaScript files locally in the project folder, you can serve them with Python's built-in HTTP server[span_31](start_span)[span_31](end_span):

```bash
python -m http.server 8000
