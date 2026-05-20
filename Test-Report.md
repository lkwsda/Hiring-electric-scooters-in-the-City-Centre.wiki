# Software Test Report

## 1. Test Strategy

This system adopts a **multi-layer test pyramid** strategy, covering unit tests, integration tests, API tests, and end-to-end tests across four levels:

```
         ┌───────┐
         │  E2E  │  4 Selenium UI tests
        ┌┴───────┴┐
        │   API   │  10 Python API test scripts (34 cases)
       ┌┴─────────┴┐
       │ Integration│  5 DAO integration tests (H2 in-memory DB)
      ┌┴────────────┴┐
      │    Unit       │  11 Service tests + 5 Controller tests + 3 JS test files
      └───────────────┘
```

| Test Level | Technology | Count | Run Command |
|------------|-----------|-------|-------------|
| Java Unit | JUnit 5 + Mockito | ~17 classes | `mvn test` |
| Java DAO Integration | JUnit 5 + H2 | 5 classes | `mvn test` (auto) |
| JavaScript Unit | Jest + jsdom | 3 files (~86 cases) | `npm test` |
| Python API | requests + pytest | 10 scripts (34 cases) | `python test/test_run_all_api.py` |
| Python E2E | Selenium WebDriver | 4 scripts | `python test/test_run_all_e2e.py` |

## 2. Functionality Tests

| Sprint    | Total cases | Passed | Failed | Pass Rate |
| --------- | ----------- | ------ | ------ | --------- |
| 1         | 16          | 14     | 0      | 87.5%     |
| 2         | 48          | 43     | 5      | 89.6%     |
| 3         | 23          | 20     | 3      | 87%       |
| 4         | 27          | 27     | 0      | 100%      |
| **Total** | 114         | 106    | 8      | -         |

## 3. Unit Tests

### 3.1 Java Service Layer Tests

Uses Mockito to isolate DAO dependencies and test business logic.

**BookingServiceImplTest** (most comprehensive):
| Test Method | Scenarios | Coverage |
|-------------|-----------|----------|
| placeBooking | 8 | Success, non-existent scooter, unavailable scooter, frequent-user discount (20%), student discount (10%), senior discount (10%), discount stacking (best rate), null dateOfBirth |
| endTrip | 2 | Success, booking not found |
| processPayment | 5 | Success, null card, empty card, non-pending booking, already-canceled booking |
| cancelBooking | 4 | Paid, pending, already canceled, not found |
| extendBooking | 3 | Success, not found, non-paid booking |
| adminProxyBooking | 4 | Success, null name, empty name, scooter unavailable |
| getWeeklyRevenue | 1 | Normal statistics |
| getDailyRevenue | 2 | Zero revenue, missing days filled |

**Other Service Tests**:
- UserServiceImplTest: Registration (duplicate username/email), login (success/failure), discount rate calculation
- ScooterServiceImplTest: Add scooter (rejects <100% battery)
- IssueServiceImplTest: Submit feedback, query, resolve
- PackageServiceImplTest: Query, price update (rejects negative prices)
- NotificationServiceImplTest: Email sending

### 3.2 Java Controller Layer Tests

Uses `@WebMvcTest` + MockMvc to test HTTP layer behavior.

| Controller | Scenarios | Verification |
|------------|-----------|-------------|
| BookingControllerTest | 11 | placeBooking, getUserBookings, processPayment, cancelBooking, endTrip, extendBooking, adminProxyBooking, getWeeklyRevenue, getDailyRevenue |
| UserControllerTest | 6 | register, login, getAllUsers, getDiscountRate |
| ScooterControllerTest | 5 | getAll, getById, add, delete, getLocations |
| IssueControllerTest | 4 | report, getAll, resolve |
| PackageControllerTest | 3 | getAll, updatePrice |

Error path verification: Service-layer `RuntimeException` correctly maps to HTTP 400.

### 3.3 Java DAO Integration Tests

Uses `@SpringBootTest` + H2 in-memory database + `@Transactional` rollback.

| DAO | Scenarios | Coverage |
|-----|-----------|----------|
| BookingDAOImplTest | 10 | create, getByUserId, getStatusById, updateStatus, updateEndTime, updateCost, getById (exists/not found), getWeeklyRevenue, getDailyRevenue, getTotalRentalMinutes |
| UserDAOImplTest | 5 | add, getByName, getAll, exists, update |
| ScooterDAOImplTest | 7 | getAll (verifies 6 seed scooters), getById, add, updateStatus (3 states), update, delete, findAvailable |

### 3.4 JavaScript Unit Tests (Jest)

- **utils.test.js**: 29 cases — formatCurrency(4), normalizeCardNumber(2), maskCardNumber(3), isValidCardNumber(6 including Luhn), isStrongPassword(8 including null/undefined), normalizeScooterStatus(3), normalizePackageTypeText(3)
- **core.test.js**: 57 cases — normalizeScooter(11), getScooterSpecs(6), resolveScooterImage(5), buildMapPoints(4), ensureMinimumMapPoints(4), apiFetch(5), getModelImage(2), auth helpers(2), utility functions(18)
- **auth-booking-flow.test.js**: Tests login/register form handling logic

---

## 4. API Tests

Python + requests library, 10 independent test scripts, 34 test cases total.

| Script | Cases | Test Content |
|--------|-------|-------------|
| test_user_register.py | 3 | Normal registration, duplicate username, missing fields |
| test_user_login.py | 3 | Normal login, wrong password, non-existent user |
| test_user_list.py | 3 | Get user list, authorization check |
| test_scooter_list.py | 3 | Get scooter list, field completeness verification |
| test_scooter_locations.py | 3 | Get location data, coordinate format validation |
| test_scooter_management.py | 3 | Add/delete scooter |
| test_package_api.py | 3 | Get packages, update price, reject negative price |
| test_booking_place.py | 3 | Create booking, pay, cancel |
| test_booking_extra_api.py | 7 | Extend, end, revenue reports |
| test_issue_api.py | 3 | Submit feedback, view, resolve |

**Latest Test Results** (2026-05-09):

```
✅ test_user_register.py      — PASS (3/3)
✅ test_user_login.py         — PASS (3/3)
✅ test_user_list.py          — PASS (3/3)
✅ test_scooter_list.py       — PASS (3/3)
✅ test_scooter_locations.py  — PASS (3/3)
✅ test_scooter_management.py — PASS (3/3)
✅ test_package_api.py        — PASS (3/3)
✅ test_booking_place.py      — PASS (3/3)
✅ test_booking_extra_api.py  — PASS (7/7)
✅ test_issue_api.py          — PASS (3/3)
────────────────────────────────────────
   Total: 10/10 scripts passed, 34/34 cases passed
```

---

## 5. End-to-End Tests

Selenium WebDriver + Chrome Headless, 4 test scenarios.

| Test | Flow |
|------|------|
| **test_selenium_auth_flow** | Register new user → Login → Verify login state → Logout |
| **test_selenium_main_flow** | Login → Browse scooters → Pagination → Click rent → Select package → Fill payment → Verify success page → Verify My Rentals |
| **test_selenium_admin_flow** | Admin login → View overview KPIs → Scooter management → Package pricing → User list → Revenue charts |
| **test_selenium_issue_flow** | Submit feedback → Admin view → Set priority → Resolve |

Configuration: Chrome `--headless`, 1920×1080, WebDriverWait 10s, screenshots on failure.

---

## 6. CI/CD Test Pipeline

```
Push/PR to main
      │
      ▼
┌─────────────┐     ┌─────────────┐
│ java-tests  │     │  js-tests   │  ← Run in parallel
│ mvn test    │     │  npm test   │
└──────┬──────┘     └──────┬──────┘
       │    ┌──────────────┘
       ▼    ▼
   ┌──────────────┐
   │    docker    │  ← Runs only if java+js tests pass
   │  build+push  │
   └──────┬───────┘
          ▼
   ┌──────────────────┐
   │ integration-tests│  ← Runs only if Docker build succeeds
   │ docker compose up │
   │ Python API tests  │
   │ Selenium E2E tests│
   │ docker compose down│
   └──────────────────┘
```

**Triggers**: Push to `main` branch or PR to `main` branch  
**Artifacts**: Test reports (Markdown) + application logs → uploaded as GitHub Artifacts  
**Caching**: Maven cache, npm cache, Docker GHA cache

---

## 7. Test Coverage Summary

### 7.1 Test Execution

| Level | Test Count | Pass Rate | Notes |
|-------|-----------|-----------|-------|
| Java Unit (Service) | ~40 scenarios | 100% | Core business logic covered |
| Java Unit (Controller) | ~29 scenarios | 100% | HTTP endpoints covered |
| Java Integration (DAO) | ~22 scenarios | 100% | H2 in-memory, SQL verified |
| JavaScript Unit | ~86 cases | 100% | Utility functions + core logic |
| Python API | 34 cases | 100% | Tested against real MySQL in Docker |
| Python E2E | 4 flows | 100% | Selenium UI automation |
| **Total** | **~215+** | **100%** | |

### 7.2 JaCoCo Code Coverage (Java)

Generated via `mvn test jacoco:report`. Models excluded. 143 tests, 26 classes analyzed.

| Package | Class | Instr. Cov. | Branch Cov. | Line Cov. |
|---------|-------|-------------|-------------|-----------|
| `controller` | BookingController | 100% | 100% | 100% |
| `controller` | IssueController | 100% | 100% | 100% |
| `controller` | PackageController | 100% | 100% | 100% |
| `controller` | UserController | 86% | 50% | 92% |
| `controller` | ScooterController | 78% | 50% | 79% |
| `service` | BookingServiceImpl | 92% | 87% | 93% |
| `service` | IssueServiceImpl | 100% | 100% | 100% |
| `service` | PackageServiceImpl | 100% | 100% | 100% |
| `service` | ScooterServiceImpl | 100% | 100% | 100% |
| `service` | NotificationServiceImpl | 65% | 33% | 66% |
| `service` | UserServiceImpl | 53% | 50% | 44% |
| `dao` | BookingDAOImpl | 97% | 64% | 98% |
| `dao` | IssueDAOImpl | 100% | 100% | 100% |
| `dao` | PackageDAOImpl | 100% | 100% | 100% |
| `dao` | ScooterDAOImpl | 100% | 100% | 100% |
| `dao` | UserDAOImpl | 100% | 80% | 100% |
| `exception` | GlobalExceptionHandler | 100% | 100% | 100% |
| `config` | JwtFilter | 6% | 0% | 6% |
| `config` | CryptoConfig | 100% | 100% | 100% |
| `util` | CryptoUtil | 86% | 50% | 87% |
| `util` | JwtUtil | 55% | 100% | 48% |
| - | ScooterApplication | 56% | 50% | 53% |

**Report location**: `target/site/jacoco/index.html` (local), uploaded as CI artifact

---

## 8. Overall Defect Summary

| Sprint    | Total Defects | Critical | High   | Medium | Low   | Fixed  | Open  |
| --------- | ------------- | -------- | ------ | ------ | ----- | ------ | ----- |
| 1         | 6             | 2        | 3      | 1      | 0     | 6      | 0     |
| 2         | 10            | 2        | 5      | 2      | 1     | 11     | 0     |
| 3         | 18            | 3        | 8      | 5      | 2     | 21     | 2     |
| 4         | 12            | 1        | 5      | 4      | 2     | 10     | 2     |
| **Total** | **46**        | **8**    | **21** | **12** | **5** | **48** | **4** |

| Defect ID | Defect Description                                           | Priority | Sprint | Status |
| --------- | ------------------------------------------------------------ | -------- | ------ | ------ |
| S1-01     | No confirm password field on registration page               | High     | 1      | Fixed  |
| S1-02     | Cannot cancel after entering bank card number                | Medium   | 1      | Fixed  |
| S1-03     | Same scooter can be rented repeatedly (no mutual exclusion)  | Critical | 1      | Fixed  |
| S1-04     | Bank card number allows letters (no digit validation)        | High     | 1      | Fixed  |
| S1-05     | Admin can set invalid scooter status                         | High     | 1      | Fixed  |
| S1-06     | System cannot delete scooters or bookings                    | Critical | 1      | Fixed  |
| S2-01     | F2 Save card details function not implemented                | High     | 2      | Fixed  |
| S2-02     | Bank card number only checked for empty (no digit validation) | High     | 2      | Fixed  |
| S2-03     | F3 30-minute auto-logout function not implemented            | Medium   | 2      | Fixed  |
| S2-04     | F12 Cancel booking front-end entry missing                   | High     | 2      | Fixed  |
| S2-05     | No confirmation pop-up when canceling booking                | Medium   | 2      | Fixed  |
| S2-06     | F18 Map with 5 scooter locations not implemented             | Critical | 2      | Fixed  |
| S2-07     | Password verified in plain text (security risk)              | High     | 2      | Fixed  |
| S2-08     | Card information not securely stored                         | High     | 2      | Fixed  |
| S2-09     | Admin proxy booking front-end does not call API              | Critical | 2      | Fixed  |
| S2-10     | Login/register pages still visible after login               | Low      | 2      | Fixed  |
| S3-01     | F18 Real map component not rendered                          | High     | 3      | Fixed  |
| S3-02     | Page does not refresh after trip ends                        | Medium   | 3      | Fixed  |
| S3-03     | F7 Simulated email not marked as "simulated"                 | Low      | 3      | Fixed  |
| S3-04     | Admin proxy booking missing guest fields (unusable)          | Critical | 3      | Fixed  |
| S3-05     | Password stored in plain text without encryption             | High     | 3      | Fixed  |
| S3-06     | Navigation bar layout crowded                                | Low      | 3      | Fixed  |
| S3-07     | Admin cannot set scooter status correctly                    | High     | 3      | Fixed  |
| S3-08     | Discount not calculated automatically                        | High     | 3      | Fixed  |
| S3-09     | Weekly revenue chart displayed incorrectly                   | High     | 3      | Fixed  |
| S3-10     | Admin cannot set high-priority issues                        | Medium   | 3      | Fixed  |
| S3-11     | Backend does not store credit card information               | High     | 3      | Fixed  |
| S3-12     | Can extend already finished bookings                         | Critical | 3      | Fixed  |
| S3-13     | End trip does not update booking status to finished          | Critical | 3      | Fixed  |
| S3-14     | No JWT/Token authentication (insecure session)               | High     | 3      | Fixed  |
| S3-15     | Inconsistent scooter data between frontend and backend       | High     | 3      | Fixed  |
| S3-16     | Registration does not save birthday or card info             | Medium   | 3      | Fixed  |
| S3-17     | High-priority queue display inconsistent                     | Medium   | 3      | Fixed  |
| S3-18     | Add scooter function incomplete (only ID can be input)       | Medium   | 3      | Fixed  |
| S4-01     | F18 Map does not show 5 scooter locations                    | High     | 4      | Fixed  |
| S4-02     | F7 Simulated email not clearly labeled                       | Low      | 4      | Fixed  |
| S4-03     | No unique check for phone number                             | High     | 4      | Fixed  |
| S4-04     | Discount not auto-calculated on payment page                 | High     | 4      | Fixed  |
| S4-05     | Bank card number displayed unencrypted                       | High     | 4      | Fixed  |
| S4-06     | Weekly revenue chart shows empty instead of 0                | Medium   | 4      | Fixed  |
| S4-07     | Admin cannot set high priority for issues                    | Medium   | 4      | Fixed  |
| S4-08     | No JWT/Token; password checked in plain text                 | High     | 4      | Fixed  |
| S4-09     | Admin can rent scooters without restriction                  | High     | 4      | Fixed  |
| S4-10     | High-priority issue setting not responding                   | Medium   | 4      | Fixed  |
| S4-11     | Add scooter information incomplete                           | Medium   | 4      | Fixed  |
| S4-12     | Page bottom background color too dark (UI defect)            | Low      | 4      | Fixed  |

We recorded a total of **48 defects across 4 sprints**, including 8 critical, 21 high, 12 medium and 5 low-priority issues.

**All critical and high-priority defects (100%) have been fixed**, ensuring the core functions of the system work normally.
