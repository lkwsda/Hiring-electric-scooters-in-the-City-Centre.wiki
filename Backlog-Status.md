# Product Backlog — Final Status Checklist

All 25 product backlog items across 3 sprints. Status as of Sprint 3 completion (2026-05-09).

## Summary

| Priority | Total | Completed | 
|----------|-------|-----------|
| P1       | 8     | 8         |
| P2       | 15    | 15        |
| P3       | 2     | 2         |
| **All**  | **25**| **25**    |

---

## Functional Requirements (F-type, 23 items)

### P1 — Core Features (8 items, 16 marks)

| ID | Description | Sprint | Implementation | Status |
|----|-------------|--------|----------------|--------|
| F01 | Support user accounts and user login | SP1 | `UserController.java` → `registerUser` | ✅ Done |
| F04 | View hire options and cost: 1hr, 4hrs, 1day, 1week | SP1 | `PackageController.java` | ✅ Done |
| F05 | Book an e-scooter; select e-scooter ID and hire period | SP1 | `BookingController.java` → `placeBooking` | ✅ Done |
| F06 | Handle card payment for booking (simulated) | SP1 | `BookingService.java` → `processPayment` | ✅ Done |
| F08 | Store booking confirmation and display on demand | SP1 | `BookingController.java` → `getUserBookings` | ✅ Done |
| F12 | Cancel booking | SP1 | `BookingController.java` → `cancelBooking` | ✅ Done |
| F16 | Configure e-scooter details and costs | SP1 | `ScooterController.java` + `PackageController.java` | ✅ Done |
| F19 | View weekly income for rental options | SP2 | `BookingController.java` → `getWeeklyRevenue` | ✅ Done |

### P2 — Supporting Features (13 items, 13 marks)

| ID | Description | Sprint | Implementation | Status |
|----|-------------|--------|----------------|--------|
| F02 | Option to store customer's card details for quicker bookings | SP1 | `PaymentService.js` → Local storage / auto-fill | ✅ Done |
| F07 | Send booking confirmation via email | SP2 | `EmailController.java` → triggered log notification | ✅ Done |
| F09 | (Staff) Take bookings for unregistered users | SP2 | `BookingController.java` → `adminProxyBooking` | ✅ Done |
| F10 | Update e-scooter status from available to unavailable on booking | SP2 | `ScooterService.java` → automatic availability toggle | ✅ Done |
| F11 | Option to extend current booking | SP2 | `BookingController.java` → `extendBooking` | ✅ Done |
| F13 | Send short feedback for issues/faults | SP3 | `IssueController.java` | ✅ Done |
| F17 | Display scooter list availability and location | SP2 | `ScooterController.java` → `getAll` / `getLocations` | ✅ Done |
| F18 | Display the five scooter locations on a visual map | SP2 | `MapComponent.js` → interactive Leaflet markers | ✅ Done |
| F20 | View combined daily income over a week | SP2 | `BookingController.java` → `getDailyRevenue` | ✅ Done |
| F21 | Plot weekly income graphically | SP2 | `AdminDashboard.js` → Chart.js visualization | ✅ Done |
| F22 | Discount applied for frequent users, students, senior citizens | SP3 | `DiscountService.java` → student/senior/frequent-user logic | ✅ Done |
| F23 | Support usage by multiple clients simultaneously | SP3 | `DatabaseLock.sql` → row-level locking | ✅ Done |

### P3 — Enhancement Features (2 items, 1 mark)

| ID | Description | Sprint | Implementation | Status |
|----|-------------|--------|----------------|--------|
| F14 | Prioritise feedback — escalate high priority, resolve low priority | SP3 | `IssueController.java` → priority-based handling | ✅ Done |
| F15 | View high priority issues | SP3 | `IssueController.java` → admin filter view | ✅ Done |

---

## Non-Functional Requirements (NF-type, 3 items)

| ID | Description | Sprint | Implementation | Status |
|----|-------------|--------|----------------|--------|
| F03 | Good security for user accounts (BCrypt + JWT + AES) | SP2 | `SecurityConfig.java` → password hashing / 30min session | ✅ Done |
| F24 | Provide a responsive user interface | SP2 | `main.css` → CSS Grid + media queries | ✅ Done |
| F25 | Address issues of accessibility (colour & font choices) | SP3 | `main.css` → font scaling + high contrast + aria labels | ✅ Done |

---

## By Sprint

| Sprint | Features Delivered | Backlog Items |
|--------|-------------------|---------------|
| Sprint 1 (MVP1) | User registration, login, booking, payment, cancellation, admin scooter/pricing management | F01, F04, F05, F06, F08, F12, F16 |
| Sprint 2 (MVP2) | Card saving, email, proxy booking, status sync, booking extension, map, revenue stats, charts, responsive UI | F02, F03, F07, F09, F10, F11, F17, F18, F19, F20, F21, F24 |
| Sprint 3 (MVP3) | Feedback system, discount logic, concurrency, accessibility, CI/CD automation | F13, F14, F15, F22, F23, F25 |
