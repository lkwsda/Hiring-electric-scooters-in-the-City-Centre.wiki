# Meeting Minutes (Cumulative Record: Sprint 1 - Sprint 4)

## 🟢 SPRINT 1: Foundation & MVP1

### 1. Sprint 1 Planning Meeting
* **Date**: 2026-02-24
* **Attendance**: All members present
* **Agenda**:
    * **Architecture**: Decided to use Spring Boot while continuing to integrate the native Java DAO architecture to ensure data access stability.
    * **Roles**: Wang (Backend setup/DAO), Ma (Frontend UI research), Yang (Test environment).
    * **Goal**: Complete the core logic for user Registration this week.

### 2. Progress Sync 01 (Sprint 1)
* **Date**: 2026-03-04
* **Attendance**: All members present
* **Updates**:
    * **Backend**: Completed Spring Boot config and DAO integration (Mar 2); completed Registration logic (Mar 3).
    * **Frontend**: Established basic HTML page skeleton.
    * **Discussion**: Confirmed JSON data exchange format for APIs.

### 3. Progress Sync 02 (Sprint 1)
* **Date**: 2026-03-11
* **Attendance**: All members present
* **Updates**:
    * **Development**: Scooter Booking and Cancellation functions initially implemented.
    * **QA**: Yang fixed 2 bugs identified in the first round of Registration testing.
    * **Agenda**: Focus on the Admin-side revenue statistics module next.

### 4. Progress Sync 03 (Sprint 1)
* **Date**: 2026-03-17
* **Attendance**: All members present
* **Updates**:
    * **Outcome**: Admin Revenue stats and simulated payment workflow fully developed.
    * **Integration**: Performed joint testing and fixed interaction issues in script.js.
    * **Resolution**: Zheng to finalize Wiki; team prepared for Sprint 1 Gradescope submission.

### Ad-hoc Meeting: Frontend Merge & Script Repair
* **Date**: 2026-03-18
* **Attendance**: All members present
* **Details**: Discovered a logic loophole in script.js regarding status updates during merging. Ma corrected the script, and Wang assisted in data link testing. Confirmed normal function and executed PR #1.

---

## 🟡 SPRINT 2: Expansion & MVP2

### 5. Sprint 2 Planning Meeting
* **Date**: 2026-03-24
* **Attendance**: All members present
* **Agenda**:
    * **Goal Setting**: Deliver MVP2. Focus on booking closed-loop, data visualization, and responsive adaptation.
    * **Task Allocation**: Wang (F03, F10, F11); Ma (F18, F20/21, F24); Yang (QA); Zheng (V2.0 Requirements).
    * **Technical**: Maintained native DAO architecture; introduced chart plugins for the frontend.

### 6. Progress Sync 01 (Sprint 2)
* **Date**: 2026-03-31
* **Attendance**: All members present
* **Updates**:
    * **Backend**: Completed F10 real-time status sync interface (auto-locking vehicles post-booking).
    * **Frontend**: Established F24 responsive layout framework for multi-device compatibility.
    * **Discussion**: Confirmed coordinate data for the 5 static map markers (F18).

### 7. Progress Sync 02 (Sprint 2)
* **Date**: 2026-04-07
* **Attendance**: All members present
* **Updates**:
    * **Security & Notification**: Implemented F03 session timeouts and F07 simulated email API.
    * **Visualization**: Completed UI development and data rendering for F20/F21 revenue charts.
    * **QA**: Fixed a logic bug in F02 (Saved Payment Cards) regarding local storage.

### 8. Sprint 2 Review & Integration Meeting
* **Date**: 2026-04-10
* **Attendance**: All members present
* **Outcomes**:
    * **Acceptance**: MVP2 core features (Map, Extension, Revenue Stats) passed integration testing and meet DoD.
    * **Documentation**: Zheng finalized the Requirements V2.0 and updated the Wiki structure.
    * **Future**: Formally accepted SP2 deliverables; discussed F13 optimization for Sprint 3.

---

## 🔴 SPRINT 3: Full Closure & Automation

### 9. Sprint 3 Planning Meeting
* **Date**: 2026-04-15
* **Attendance**: All members present
* **Agenda**:
    * **Closure Goals**: Resolve legacy bugs from SP1/2 and complete remaining features (F13-F25).
    * **Automation Strategy**: Designated Yang as the core lead for building the GitHub Actions CI/CD pipeline.
    * **Priority**: Prioritized Bug fixes over new features to ensure a stable final demonstration.

### 10. Progress Sync 01 (Sprint 3)
* **Date**: 2026-04-22
* **Attendance**: All members present
* **Updates**:
    * **Feature Development**: Initial implementation of the Feedback system (F13) and priority-based issue handling (F14) completed.
    * **Bug Fixes**: Fixed registration logic allowing multiple accounts per phone number.
    * **Challenge**: Identified responsiveness issues in the navigation bar when adjusting font sizes/contrast.

### 11. Progress Sync 02 (Sprint 3)
* **Date**: 2026-04-29
* **Attendance**: All members present
* **Updates**:
    * **Development**: Completed the Discount logic (F22) for students/seniors and fixed the Weekly Revenue SQL hard-coding bug.
    * **QA**: Yang completed the automated test scripts for core interfaces (Login, Booking, Payment).
    * **Documentation**: Zheng initiated the first draft of the User Manual and final Backlog Status list.

### 12. Sprint 3 Review & Final Integration
* **Date**: 2026-05-09
* **Attendance**: All members present
* **Outcomes**:
    * **Acceptance**: Full business loop (Booking -> Payment -> End -> Statistics) verified via automation. Overall case pass rate: 65%.
    * **Legacy Issues**: Acknowledged unresolved issues with F18 (Real Map Markers) due to environment constraints.
    * **Documentation**: Zheng verified all deliverables, including RTM V3, the Test Report, and the User Manual.

---

## 🔵 SPRINT 4: Final Delivery & Acceptance

### 13. Sprint 4 Final Review & Demo Prep
* **Date**: 2026-05-10
* **Attendance**: All members present
* **Agenda**:
    * **Final Inspection**: Conducted a full system walkthrough to ensure zero critical bugs for the demonstration.
    * **Deliverables Check**: Zheng confirmed the completion and accuracy of the User Manual and Backlog Status List.
    * **Demo Strategy**: Assigned presentation roles; Wang and Ma to handle technical Q&A, Zhong to lead the flow.

### 14. Project Acceptance & Live Demonstration
* **Date**: 2026-05-11 (Scheduled)
* **Attendance**: All members present & Evaluators
* **Outcomes**:
    * **Demonstration**: Executed the complete end-to-end scenario (Registration -> Map Navigation -> Booking -> Real-time Sync -> Payment with Discount -> Feedback).
    * **Handover**: Final project Wiki and code repository archived as the permanent delivery standard.