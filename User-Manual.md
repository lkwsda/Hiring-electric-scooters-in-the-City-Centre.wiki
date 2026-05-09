# User Manual — E-Scooter Rental System

## 1. Getting Started

### System Requirements
- Modern browser (Chrome 90+, Edge 90+, Firefox 88+)
- JavaScript enabled
- Internet connection (for map tiles from OpenStreetMap)

### Accessing the System
Open your browser and navigate to `http://localhost:8080`. The system supports both desktop and mobile devices with a responsive layout that adapts automatically.

### Accessibility Features
- **Skip to content**: Press Tab on first load to jump past navigation to main content
- **Font sizing**: Click **A-** / **A+** buttons in the top toolbar to adjust text size across the entire interface
- **High contrast**: Click the contrast toggle button (half-circle icon) for high-contrast colour scheme
- All interactive elements include `aria-label` attributes and `aria-live` regions for screen reader support

---

## 2. Regular User Guide

### 2.1 Create an Account

1. On the login page, click the **Register** tab
2. Fill in the registration form:

| Field | Requirement |
|-------|-------------|
| Full Name | Your real name |
| Email | Valid email address |
| Phone Number | Contact number |
| Date of Birth | Format `yyyy-MM-dd` (e.g. `2001-05-20` — used for age-based discount calculation) |
| Password | Minimum 8 characters |
| Confirm Password | Must match password exactly |

3. Enter credit card details:
   - **Card Number**: 16-digit format (e.g. `1234 5678 9012 3456`)
   - **Expiry Date**: MM/YY format
   - **CVV**: 3-digit security code
4. Tick the checkbox to accept Terms & Conditions and Insurance Policy
5. Click **Register & Bind Card**

> Your date of birth determines discount eligibility: age under 22 qualifies for student discount (10%), age 60+ qualifies for senior discount (15%).

### 2.2 Log In

1. On the login page, switch to the **Login** tab
2. Enter your **Username** and **Password**
3. Click **Login**
4. On success, you are redirected to the Home page showing "Welcome [name]"

> **Security note**: Sessions expire after 30 minutes of inactivity. Error messages are intentionally generic (e.g. "Invalid credentials") to prevent account enumeration.

### 2.3 Browse Available Scooters

1. From the navigation bar, click **Available Scooters**
2. The page shows the scooter fleet with:
   - Scooter ID, model, and image
   - Battery level indicator
   - Current status badge: Available (green) / Rented (orange) / Maintenance (red)
   - Location displayed on an interactive Leaflet map with 5 rental point markers
3. Use pagination controls at the bottom to browse more scooters
4. **View details**: Click on any scooter card to see full specifications, location, and availability

### 2.4 Book a Scooter

1. From the scooter list, find an **Available** scooter and click **Rent**
2. On the Rent page:
   - **Scooter ID**: Pre-filled from your selection
   - **Rental Package**: Choose from:

   | Package | Price |
   |---------|-------|
   | 1 Hour | $5.00 |
   | 4 Hours | $15.00 |
   | 1 Day | $30.00 |
   | 1 Week | $120.00 |

   - **Payment Card**: Your saved card is pre-filled, or enter a new one
3. Review the cost — any applicable discount is shown in the breakdown
4. Click **Confirm Booking**
5. The scooter status changes to **Rented** immediately to prevent double-booking

### 2.5 Complete Payment

1. After booking, you are redirected to the payment page
2. Your saved card number is pre-filled if available
3. For testing, enter any 8+ digit number (e.g. `12345678`)
4. Click **Confirm Payment**
5. On success, a confirmation page displays:
   - Booking ID and timestamp
   - Scooter ID and model
   - Rental package and duration
   - Total amount paid

> This is a **simulated payment system**. No real transactions are processed. Card numbers pass a Luhn algorithm validation check.

### 2.6 View Your Rentals

1. Click **My Rentals** in the navigation bar
2. Summary statistics at the top show:
   - **Total Rentals**: Number of all bookings
   - **Active**: Currently in-progress rentals
   - **Total Spent**: Cumulative spend across all bookings
3. Booking list displayed in reverse chronological order, each showing:
   - Booking ID, Scooter ID, Package type
   - Start time, End time (or "In Progress")
   - Total cost
   - Status badge: Pending / Paid / In Progress / Completed / Cancelled

### 2.7 Extend a Booking

1. In **My Rentals**, locate an active (Paid or In Progress) booking
2. Click the **Extend** button
3. Select the additional duration you want
4. The system recalculates the cost and shows the extra charge
5. Confirm to apply the extension

> Only bookings in **Paid** or **In Progress** status can be extended. Completed or cancelled bookings do not show the extend option.

### 2.8 Cancel a Booking

1. In **My Rentals**, find the booking to cancel
2. Click **Cancel**
3. A confirmation dialog appears — review and confirm
4. The booking status changes to **Cancelled** and the scooter is released back to available

> **Pending** and **Paid** bookings can be cancelled. **In Progress** bookings cannot be cancelled — use Return Scooter instead to end the rental properly.

### 2.9 Return a Scooter (End Rental)

1. Click **Return Scooter** in the navigation bar (this link is only visible when you have an active rental)
2. The page displays your active booking details
3. Click **End Rental** to complete the trip
4. The system calculates the final cost based on actual rental duration
5. The scooter status is restored to **Available**

### 2.10 Submit Feedback / Report an Issue

1. Click **Feedback** in the navigation bar
2. Enter the **Scooter ID** that has the problem
3. Write a clear description (12–300 characters). Include:
   - Location where the issue was found
   - When it happened
   - Specific symptoms or visible damage
4. Click **Submit Issue Report**
5. Your submission appears in the **Submission History** list below the form
6. You can track the status of your submitted issues

> Priority is assigned by admin after review. Safety-critical issues are escalated to high priority automatically.

---

## 3. Administrator Guide

### 3.1 Admin Login

1. Click **Admin** in the navigation bar
2. Enter admin credentials:
   - **Default admin account**: Username `admin`, Password `123456`
3. On success, the admin dashboard opens with a sidebar navigation menu

### 3.2 Dashboard Modules

The admin sidebar provides access to the following modules:

| Module | Description |
|--------|-------------|
| **Overview** | Key performance indicators: total registered users, active scooters, today's revenue, pending issues count |
| **Scooter Management** | View, add, and remove scooters from the fleet |
| **Package & Pricing** | Configure rental package prices |
| **Revenue Analytics** | Interactive charts showing revenue by package and daily trends |
| **Feedback Management** | View, prioritise, and resolve user-submitted issues |
| **User Management** | View all registered users and their details |
| **Proxy Booking** | Create bookings on behalf of unregistered walk-in customers |

### 3.3 Manage Scooters

1. Navigate to **Scooter Management**
2. View the current fleet table with scooter ID, model, battery, status, and location
3. **Add a scooter**:
   - Enter model name
   - Battery level must be 100% for new scooters
   - Enter GPS coordinates (latitude and longitude)
   - Click **Add**
4. **Delete a scooter**: Click the delete button on any scooter row

### 3.4 Configure Pricing

1. Navigate to **Package & Pricing**
2. View all four rental packages with current prices
3. Click **Update Price** on any package
4. Enter the new price — negative values are rejected
5. Changes take effect immediately for all new bookings

### 3.5 Revenue Reports

1. Navigate to **Revenue Analytics**
2. **Weekly Revenue by Package**: Bar chart showing revenue grouped by package type (1h / 4h / 1d / 1w)
3. **Daily Revenue**: Line chart showing combined daily income over a rolling 7-day window
4. Charts are rendered with Chart.js — hover over any data point for exact values
5. Data includes all completed bookings with discounts applied

### 3.6 Manage Feedback

1. Navigate to **Feedback Management**
2. View all submitted issues with scooter ID, description, status, and priority
3. **Set Priority**: Click an issue to assign Low / Medium / High priority
4. **Resolve**: Once the issue is addressed, click **Resolve** to mark it closed
5. Use the priority filter to focus on high-priority items requiring immediate attention

### 3.7 Proxy Booking (Walk-in Customers)

1. Navigate to **Proxy Booking**
2. Fill in customer details:
   - **Guest Name** (required)
   - **Guest Phone** (required)
   - Select **Scooter ID** from available scooters
   - Select **Rental Package**
3. Click **Create Booking**
4. The booking is created immediately — no user account is required
5. The scooter status updates to Rented

### 3.8 User Management

1. Navigate to **User Management**
2. View the complete list of registered users showing:
   - Username, email, role (user/admin), registration date
3. Use this view to verify user accounts and audit registration activity

---

## 4. Discount Rules

The system automatically applies the **single best available discount** per booking:

| Discount Type | Criteria | Discount Rate |
|---------------|----------|---------------|
| Student | Date of birth indicates age under 22 | 10% off |
| Senior | Date of birth indicates age 60 or above | 15% off |
| Frequent User | More than 480 minutes (8 hours) rented in the past 7 days | 20% off |
| High Frequency | 20 or more cumulative completed bookings | 20% off |

> Discounts do not stack. The system selects the highest applicable rate. Discount is applied to the package base price at the time of booking.

---

## 5. Troubleshooting

| Problem | Likely Cause | Solution |
|---------|-------------|----------|
| Login fails repeatedly | Wrong credentials or session expired | Verify username and password. Check Caps Lock. Wait and try again. |
| "Scooter unavailable" when booking | Another user booked it first | Refresh the scooter list and select a different available scooter |
| Payment page does not load | No pending booking exists | Create a new booking first, then proceed to payment |
| Cannot extend booking | Booking is completed or cancelled | Only Paid/In Progress bookings support extension |
| Session keeps expiring | 30-minute inactivity timeout | Log in again. The timeout is a security feature. |
| Map not showing scooter locations | Internet connection issue | Check connectivity — map tiles load from OpenStreetMap CDN |
| Page layout broken | Browser compatibility or cache | Use Chrome or Edge. Clear browser cache and reload. |
| Registration rejected | Invalid date format or weak password | Use `yyyy-MM-dd` for date of birth. Password must be 8+ characters. |
