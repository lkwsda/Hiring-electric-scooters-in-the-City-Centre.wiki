## Sprint Planning

### 1. SPRINT 1
**Sprint Goal:**
Build the basic project environment and code repository, completing the Client-Server base architecture. Focus on the 8 highest-priority core features in the Product Backlog, striving to deliver an acceptable Minimum Viable Product (MVP1) before the end of this sprint.

**Initial System Design:**
The system architecture adopts a standard Client-Server architecture. The backend uses the Spring Boot framework and integrates the original native Java DAO architecture. SQLite is used as an embedded database to simplify local deployment and testing. The frontend focuses on implementing a responsive UI, prioritizing the availability of core processes such as login and booking.

**Development and Collaboration Strategy:**
Adopt an "incremental development" model, delivering features for testing immediately upon completion. Fully utilize GitHub Issues for task allocation and bug management. Strictly enforce code branch management and code review mechanisms to ensure development branch stability.

### 2. SPRINT 2
**Sprint Goal:**
Based on MVP1, further refine the booking closed-loop and develop Priority 2 (P2) features (e.g., F18 Map, F19/F20 Revenue Dashboards). The primary objective is to achieve full integration of front-end and back-end APIs and deliver a demonstrable **MVP2** version.

**Initial System Design:**
The system maintains a standard Client-Server architecture. Implemented a 30-minute inactivity session timeout mechanism (F3). Optimized real-time sync logic for order and vehicle status (F10). The frontend utilizes CSS Grid for a responsive UI and integrates the Geolocation API for location-based services.

**Development and Collaboration Strategy:**
Continued using GitHub Project Milestones to manage progress. Functional modules (F03, F07, F10, F11, etc.) are submitted via independent commits to ensure traceability. Performed comprehensive integration testing to ensure responsive adaptation across various devices.

### 3. SPRINT 3 
**Sprint Goal:**
Achieve "Full Functional Closure" by resolving legacy logic bugs from previous sprints and completing all remaining Backlog features (F13-F25). The primary objective is to ensure system stability through automated testing and deliver a production-ready **MVP3** for final demonstration.

**Initial System Design:**
Integrated **GitHub Actions** for CI/CD to automate regression testing. Enhanced backend security with **Password Hashing** (F3 upgrade) and implemented **Database Row-Level Locking** (F23) for concurrency control. The frontend integrates data visualization libraries for revenue charts (F21).

**Development and Collaboration Strategy:**
Shifted focus to "Quality Assurance and Stability." Established an automated testing pipeline to verify core business flows (Login, Booking, Payment). Finalized the **User Manual** and **Backlog Status List** to ensure documentation completeness for project handover.

### 4. SPRINT 4
**Sprint Goal:**
Achieve zero-critical-bug status with full regression verification across all system modules. The primary objective is to resolve all known bugs from previous sprints, verify the complete system through comprehensive regression testing, and deliver a polished, demonstrable final product ready for the CW2 demonstration.

**Initial System Design:**
Maintained the existing architecture with no structural changes. Focused on bug fixes in the discount calculation, revenue statistics, and booking concurrency modules. Enhanced accessibility compliance (WCAG 2.1 AA) and verified Docker containerized deployment. The CI/CD pipeline was refined to include automated regression test execution on every push to main.

**Development and Collaboration Strategy:**
All team members concentrated on their respective domains for final polish. The QA lead executed a full 27-case regression suite covering all core user flows, accessibility, responsive design, Docker deployment, and CI/CD verification. Documentation was audited for completeness and consistency across all wiki pages.


---

## Task Allocation

**Zhong (Scrum Master):**
* **SP1/2:** Organized meetings, maintained Kanban board, and ensured DoD compliance.
* **SP3:** Established the **GitHub Actions CI/CD pipeline**, monitored automated test results, and managed the final sprint milestone.
* **SP4:** Orchestrated final integration, managed the release branch, and coordinated the CW2 demonstration rehearsal.

**Ma (Frontend Development):**
* **SP1/2:** Constructed responsive UI, implemented map points (F18), and handled API integration for MVP2.
* **SP3:** Refined all UI components, implemented the **Feedback System (F13-15)** and **Revenue Charts (F21)**, and optimized global accessibility (F25).
* **SP4:** Polished responsive layout for mobile/tablet breakpoints, completed WCAG 2.1 AA accessibility audit fixes, and verified cross-browser compatibility.

**Wang (Backend Development):**
* **SP1/2:** Set up Spring Boot, designed the database, and implemented status sync (F10) and booking extensions (F11).
* **SP3:** Fixed security bugs (Password Hashing), developed **Discount Logic (F22)**, **Concurrency Control (F23)**, and finalized the feedback backend.
* **SP4:** Resolved discount calculation edge cases, fixed revenue statistics aggregation bugs, verified Docker Compose deployment, and confirmed all P1/P2 bug fixes.

**Yang (Software Testing / QA - Core Role):**
* **SP1/2:** Wrote manual test cases, performed incremental testing, and security verification.
* **SP3:** **Lead Automation Engineer**. Configured the automated test environment, developed regression scripts, and generated the final test report.
* **SP4:** **Lead QA**. Executed full 27-case regression suite (27/27 passed), conducted accessibility audit, verified Docker and CI/CD test pipelines, and finalized the Test Report and Test Cases documentation.

**Zheng (Documentation Lead):**
* **SP1/2:** Maintained requirements, organized task lists, and updated sprint progress on the Wiki.
* **SP3:** Authored the **User Manual**, finalized the **Requirements Traceability Matrix (V3)**, and verified the completion of all Backlog items.
* **SP4:** Finalized the **User Manual** with troubleshooting section, audited all wiki pages for completeness and consistency, and prepared the final Backlog Status checklist for CW2 submission.

---

## Progress Tracking

**Sprint 1 Outcomes:**
Basic environment and repository established. Wiki structure created. Database configured with DAO integration. Basic UI layout sketches completed.

**Sprint 2 Outcomes:**
Core logic for the Interactive Map and Admin Revenue Dashboards is functional. Features F03, F10, F11, and F07 merged. System integration complete with stable responsive layouts.

**Sprint 3 Outcomes:**
Full functional closure achieved (F13-F25). Security and concurrency issues resolved. **CI/CD pipeline operational** with automated regression tests passing. User Manual and final Backlog status report completed.

**Sprint 4 Outcomes:**
All 12 bugs resolved (100% fix rate). Full regression suite passed (27/27 cases). WCAG 2.1 AA accessibility compliance achieved. Docker containerized deployment verified. CI/CD pipeline stable with automated regression on every push. User Manual finalized with troubleshooting guide. All wiki documentation audited and complete. System ready for CW2 final demonstration.

---

### 5 Requirements Traceability Matrix (RTM) - Final Cumulative

| Function ID | Function Name | Priority | Internal Implementation File | Key Method/Logic |
| :--- | :--- | :--- | :--- | :--- |
| **F01** | User Registration | P1 | `UserController.java` | `registerUser` |
| **F02** | Saved Payment Card | P2 | `PaymentService.js` | Local storage / auto-fill |
| **F03** | Security Enhancement | P2 | `SecurityConfig.java` | Password Hashing / 30min Session |
| **F07** | Simulated Email | P2 | `EmailController.java` | Triggered log notification |
| **F10** | Real-time Status Sync | P2 | `ScooterService.java` | Automatic availability toggle |
| **F11** | Extend Booking | P2 | `BookingController.java` | Dynamic fee recalculation |
| **F12** | Cancellation Logic | P1 | `OrderService.java` | Confirmation dialog & Refund |
| **F13-15**| Feedback System | P3 | `FeedbackController.java` | Priority-based issue tracking |
| **F18** | Map Display Points | P2 | `MapComponent.js` | Interactive markers |
| **F19-21**| Revenue Stats & Charts | P1 | `AdminDashboard.js` | Visualization via Chart.js |
| **F22** | Discount Calculation | P3 | `DiscountService.java` | Student/Senior logic |
| **F23** | Concurrent Use | P2 | `DatabaseLock.sql` | Row-level locking for multi-client |
| **F24/25**| Responsive/Access | P2 | `main.css` | Mobile adaptation & Accessibility |