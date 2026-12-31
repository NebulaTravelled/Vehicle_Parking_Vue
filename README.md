# Vehicle Parking Management System (SmartPark)

A full-stack **multi-role, multi-floor parking management system** built with **Vue 3** and **Flask / SQLAlchemy**, supporting real-time spot availability, collision-free slot allocation, tiered dynamic pricing, commuter passes, and utilization analytics.

---

## Tech Stack

- **Frontend:** Vue 3, Vue Router, Axios, Bootstrap 5, Bootstrap Icons, `qrcode`, Vite
- **Backend:** Flask, Flask-SQLAlchemy, Flask-JWT-Extended, Flask-CORS, SQLite
- **Real-Time & Async:** Server-Sent Events (SSE), in-memory TTL cache, background CSV export jobs, scheduled daily reminders

---

## Key Features & Engineering Highlights

### 1. Strict Role-Based Access Control (Admin, Company, Customer)
- JWT-authenticated portals with role separation:
  - **Customer (`user`):** Search lots, manage vehicles, book/vacate spots, purchase commuter passes, view QR passes, and export history.
  - **Company (`company`):** Create and manage only their own multi-floor parking facilities, pricing rules, subscriptions, and facility analytics.
  - **Admin (`admin`):** Platform-wide live grid monitoring, lot/user management, analytics, cache stats, and scheduled reminder jobs.
- Booking (`POST /api/reservations`) is strictly restricted to customers (`403 Forbidden` for Admin/Company accounts). Analytics endpoints are restricted to Admin & Company accounts.

### 2. Multi-Floor Visual Facility Designer
- `ParkingFloor` model allows each floor (e.g., B2, B1, Ground, Level 1) to have independent grid dimensions and a JSON 2D layout matrix supporting **Regular bays, Accessible bays, Roads, Stairs, Elevators, Ramp Up, and Ramp Down**.
- Total capacity rolls up automatically across all floors to `ParkingLot.number_of_spots`.
- Company portal provides an interactive click-to-stamp grid editor; Admin dashboard renders a live floor-by-floor occupancy view.

### 3. Concurrency-Safe "Book Any" Allocation Engine
- Composite B-tree indexes on `parking_spots` (`(lot_id, status, floor_id, spot_type)` and `(lot_id, status, floor_number, row_idx, col_idx)`).
- Atomic row-level locking (`with_for_update(skip_locked=True)`) prevents double-booking race conditions under concurrent requests.
- Heuristic assigns the **lowest floor, nearest-to-entry** available spot automatically.

### 4. Multi-Slot & Advance Scheduling with Conflict Detection
- Customers can hold multiple concurrent active reservations across different venues, each with its own elapsed timer, live cost estimate, and digital QR pass.
- Supports both **Park Now** (immediate) and **Schedule Ahead** (advance time-window) bookings with overlapping interval collision checks (`RequestedStart < ExistingEnd AND RequestedEnd > ExistingStart`).

### 5. Dynamic & Tiered Pricing Engine
- Per-facility configurable pricing rules:
  - **Base hourly rate**
  - **24-hour daily cap**
  - **Overnight flat tariff** (10:00 PM – 7:00 AM)
  - **Peak-hour multiplier** (8:00 AM – 11:00 AM & 5:00 PM – 8:00 PM)
  - **Overstay penalty** past scheduled end time
- **Minimum 1-hour charge** on vacate or cancel (both active and scheduled reservations).
- Live running cost in the Customer dashboard mirrors the backend checkout logic (`process_reservation_checkout`) for accurate estimates.

### 6. Real-Time Updates, Caching & Background Jobs
- **Server-Sent Events (`/api/stream/spots`)** broadcast `spot_reserved` and `spot_vacated` events for live updates across clients without manual refreshes.
- **In-memory TTL caching** with prefix invalidation on lot/booking mutations and hit/miss metrics in the Admin portal.
- **Async CSV export** jobs with status polling and download links.
- **Scheduled daily reminders** endpoint supporting optional Google Chat webhook URLs.

### 7. Customer Convenience Features
- **My Garage:** Save multiple vehicles (`Car`, `SUV`, `EV`, `Motorcycle`) and mark a default for quick booking.
- **Digital QR Passes:** Downloadable PNG pass encoding the reservation or subscription payload.
- **Commuter Passes:** Monthly, Quarterly, and Annual subscriptions (**Dedicated Bay** or **Floating Access**).
- **Audit History & Monthly Summary:** Tracks full location hierarchy (`Venue → Floor → Slot`), timestamps, duration, and cost breakdown, with an embedded monthly activity report.

### 8. Analytics & Business Intelligence (Admin & Company)
- **24-hour arrival & utilization heatmap** highlighting peak windows.
- **Per-floor yield & occupancy table** (revenue, occupancy %, avg yield per spot).
- **Vehicle fleet distribution** and **dwell-time turnover** breakdowns.

---

## Project Structure

```text
Vehicle_Parking_Vue/
├── README.md
├── TODO.md
├── vehicle-parking-backend/
│   ├── app.py              # Flask API routes, billing, SSE, analytics
│   ├── models.py           # SQLAlchemy models & indexes
│   ├── cache.py            # In-memory TTL cache
│   ├── config.py           # Flask / JWT / DB configuration
│   ├── jobs.py             # Daily reminders & CSV export jobs
│   └── requirements.txt
└── vehicle-parking-frontend/
    └── src/
        ├── views/          # LandingPage, UserView, CompanyView, AdminView
        ├── components/     # Login & Register components
        └── router/         # Vue Router setup
```

---

## Local Setup

### Backend (Flask)
```bash
cd vehicle-parking-backend
pip install -r requirements.txt
python app.py
```
Runs at `http://localhost:5000`.

### Frontend (Vue 3 + Vite)
```bash
cd vehicle-parking-frontend
npm install
npm run dev
```
Build for production:
```bash
npm run build
```

---

## Key Implementation Notes
- **Billing policy:** Vacating or cancelling a booking charges a minimum of **1 hour** (no free grace-period waiver).
- **QR Passes:** Generated client-side with `qrcode` as downloadable PNG passes for bookings and commuter subscriptions.
