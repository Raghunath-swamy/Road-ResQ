# RoadResQ — Unified Vehicle Assistance & Fleet Rental Platform

> **Final-Year BE Computer Science Engineering Capstone Project**  
> A full-stack, responsive, multi-role web application connecting motorists with verified emergency roadside assistance, mobile EV rapid charging, doorstep maintenance, and zero-security-deposit vehicle rentals.

---

## 🌟 Executive Summary

**RoadResQ** is an enterprise-grade automotive assistance and rental ecosystem designed to address critical trust, safety, and operational challenges in roadside services and peer/commercial fleet rentals. 

### Core Pillars:
1. **24x7 Emergency Roadside Assistance**: Instant dispatch for breakdowns, tyre punctures, battery jump-starts, towing, and emergency fuel shortage. Upfront base pricing with mandatory customer approval for any extra charges.
2. **Specialized EV Assistance (Emergency Subsection)**: Mobile DC fast charging SOS vans, live directory and map of operational EV charging hubs, guided symptom-based troubleshooting, and EV-certified flatbed recovery.
3. **Doorstep Vehicle Care**: Category A (Cleaning & Detailing) and Category B (Maintenance & Servicing) available for immediate or scheduled booking with 30-minute provider response deadlines and a 24-hour auto-closure protocol.
4. **Two-Sided Vehicle Rentals (Zero Security Deposit Guarantee)**: Self-drive marketplace for two-wheelers, passenger cars, and commercial LCVs. Features mandatory owner document verification, timestamped handover/return condition photo audits, and an exact 30-minute payment reservation window. **Strictly zero security deposit is collected or deducted.**
5. **7-Day Complaint Guarantee & Admin Arbitration**: Customers retain a 7-day post-completion complaint window with full investigation, rework mandates, and refund tracking, along with one further administrative review right.

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18 (TypeScript), Vite 5, Tailwind CSS |
| **Icons & Maps** | Lucide React, Leaflet & React-Leaflet (OpenStreetMap) |
| **Backend & DB** | Supabase, PostgreSQL 15+ with Row Level Security (RLS) |
| **Storage** | Supabase Storage / Secure Signed Private Buckets |
| **Date & Time** | `date-fns` for deadline tracking and relative timestamps |
| **State & Persistence** | Dual-mode reactive store with localStorage persistence & instant Live Supabase connector |

---

## 👥 Multi-Role User Support

| Role | Persona / Pre-seeded Email | Key Capabilities |
|---|---|---|
| **Customer** | `customer@roadresq.com` | Register vehicles, request emergency SOS, book doorstep care, browse rentals, upload DL/address proof, track orders, pay via sandbox gateway, rate & file complaints. |
| **Service Provider** | `service@roadresq.com` | Manage offered services catalog, update base prices, accept/reject requests within deadline, request extra charge customer approvals, record job completions. |
| **Rental Provider** | `rental@roadresq.com` | Manage vehicle listings (photos, specs, address-proof rules), privately review renter documents, approve/reject requests, record handover/return condition reports. |
| **Combined Provider (Both)** | `both@roadresq.com` | Single unified account with an instant switcher between **Service Management** and **Rental Management**. |
| **Platform Administrator** | `admin@roadresq.com` | Verify provider legal & EV credentials, suspend/reactivate accounts, arbitrate customer complaints (rework/refunds), decide rental condition disputes, monitor real revenue metrics. |

---

## 🚀 Quick Start & Installation

### 1. Prerequisites
- **Node.js**: v18.0.0 or higher (v20+ recommended)
- **npm** or **pnpm**

### 2. Clone and Install Dependencies
```bash
# Navigate to the workspace directory
cd roadreq

# Install dependencies
npm install
```

### 3. Environment Variables
Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```

Contents of `.env`:
```env
# Optional: Enter your live Supabase credentials to connect to live PostgreSQL
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here

VITE_APP_NAME=RoadResQ
VITE_APP_ENV=development
VITE_ENABLE_MOCK_FALLBACK=true
```

> **Note on Academic Evaluation**: When `VITE_SUPABASE_URL` is left unconfigured or contains placeholder values, RoadResQ automatically activates its **In-Memory & LocalStorage Academic Evaluation Engine**, fully pre-seeded with verified providers, sample vehicles, active bookings, condition reports, and complaints.

### 4. Running the Development Server
```bash
npm run dev
```
Open your browser at `http://localhost:5173`.

### 5. Production Build
```bash
npm run build
npm run preview
```

---

## 🗄️ Database Architecture & Migrations

The complete, production-ready PostgreSQL database schema is available in:
📁 `supabase/migrations/20261102_initial_schema.sql`

It creates all required database entities:
- `profiles` & `user_roles`
- `customer_vehicles` & `addresses`
- `provider_profiles`, `provider_services`, `provider_service_areas`, `provider_availability`
- `rental_listings` & `rental_availability` (Strictly zero deposit columns)
- `documents` & `document_reviews` (Private, role-based review access)
- `emergency_bookings` (15-min response deadline tracking)
- `doorstep_bookings` (Immediate vs Scheduled, 30-min response deadline, 24-hr auto-close)
- `rental_bookings` (30-min payment deadline, owner approval mandatory)
- `extra_charge_requests` (Customer approval required before work)
- `payments` & `refunds`
- `service_completion_records` (24h auto-closure as "Closed — No Response")
- `condition_reports` & `condition_photos` (Before handover & after return)
- `disputes` & `complaints` (7-day window, 1 further review appeal)
- `reviews`, `review_responses`, `moderation_reports`
- `notifications` & `audit_logs`
- Comprehensive **Row Level Security (RLS)** policies restricting access strictly per user role.

---

## 🧪 Evaluator Walkthrough Guide

To evaluate the complete full-stack workflow during a capstone presentation:

1. **Quick Persona Switching**:
   - Use the top bar at the very top of the screen to switch between **Customer**, **Service Provider**, **Rental Provider**, **Both (Combined)**, and **Admin** with 1 click.
2. **Emergency Roadside Request**:
   - As Customer, click **Emergency 24x7** in the navbar.
   - Choose a breakdown category (e.g. *Flat Tyre / Puncture*).
   - Select your registered vehicle, describe the symptom, and pinpoint your coordinates on the map.
   - Select a verified provider and click **Dispatch Emergency Request**.
   - Watch the 15-minute response deadline counter. Switch to Service Provider or use the demo simulation button to accept the job, simulate completion, and record payment.
3. **EV Assistance & Guided Diagnostics**:
   - Click **EV Assistance** in the navbar.
   - Try the **Low Battery Protocol** to locate nearby DC charging hubs, dispatch a mobile DC fast charger van, or request EV flatbed recovery.
   - Try the **Guided EV Symptom Assessment** answering targeted checks for high-voltage and 12V auxiliary diagnostics, with high-voltage electrical safety warnings clearly displayed.
4. **Doorstep Services (Cleaning & Maintenance)**:
   - Click **Doorstep Services**.
   - Book an immediate or scheduled slot (e.g. *Eco Foam Deep Wash & Wax Polish*).
   - Once completed by the provider, test the customer confirmation flow: verify how 24h auto-closure records "Closed — No Response" rather than "Customer Confirmed", preserving 7-day complaint rights.
5. **Vehicle Rentals (Zero Deposit Policy)**:
   - Click **Vehicle Rentals**.
   - Filter vehicles, inspect features, and submit a booking with Driving Licence and Address Proof.
   - Experience the **Mandatory Owner Approval** step.
   - Observe the **Exact 30-Minute Payment Deadline** triggered upon owner approval.
   - Test condition reports (odometer and timestamped photos) before handover and upon return.
6. **Admin Console**:
   - Switch to **Admin** persona.
   - Review pending provider accreditations and approve/reject documents with recorded reasons.
   - Arbitrate customer complaints, decide mandatory rework or refunds, and handle 2nd review appeals.
   - Inspect live database analytics for revenue, bookings, and active providers.

