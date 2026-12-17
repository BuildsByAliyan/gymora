# Features

Gymora is split into three surfaces: the public website, online admission and the owner dashboard. This page lists what each one does.

All screens are in the [README](../README.md) and in the [case study PDF](PROJECT-CASE-STUDY.pdf).

## Public website

- Full-screen hero with one main action: **Join now**
- About section with a swipeable gallery of the training zones
- "Why us" bento grid: certified coaches, serviced machines, sessions Monday to Saturday, QR smart entry
- Machine catalogue with photos and category filters (same data the owner manages in the dashboard)
- Karate section: age groups (kids 5-12, teens 13-17, adults 18+), belt ladder, coach profiles, batch timings
- Schedule: gym morning (6:00 to 10:00 AM) and evening (4:00 PM to 1:00 AM), open days shown as chips
- Plans: gym Rs 1,000 to join (admission plus first month), then Rs 800 per month. Karate Rs 2,000 per month
- Gallery mosaic, contact section with Call and WhatsApp buttons, address with map link and a message form
- Footer with quick links, contact details and timings on every page
- Phone first: every section adapts to small screens

## Online admission

- 3-step form: personal details, program, photo and confirm
- Gym or Karate in one tap, with the package and price shown straight away
- Optional photo upload (the photo is printed on the member card)
- Review screen with edit buttons before sending
- "Thank you" page that explains what happens next, with a printable admission form
- No payment online. The gym calls or WhatsApps within one working day, and the fee is paid at the gym

## Owner dashboard

### Overview
- Income, expenses, net profit, inside gym now and pending fees
- Total members, gym members, karate students and new admissions
- Today's attendance, broken machines and auto-inactive count
- Filters: Today, This week, This month, Custom, and All, Gym, Karate
- Sparklines inside the cards show the trend

### Online admissions inbox
- Pending, Approved and Rejected tabs
- Quick actions: view, call, WhatsApp, approve, reject
- Approving creates the member and the roll number

### Members
- One searchable list: search by name, phone or roll number
- Filters for type, status and batch, plus a "fees due" filter
- Member profile: roll number, package, batch, joining and expiry dates
- 12-month fee grid: paid and unpaid months are clear at a glance
- Add a new member in under a minute, with the fee breakdown shown before saving
- Receive fees, print card, freeze, edit, mark exempt, WhatsApp
- Export members as CSV

### QR member cards
- Printable PVC-size card (front and back) with a QR code for the gate
- Flip preview, print, download as PDF, send on WhatsApp
- Optional blank fee boxes on the back so months can be stamped by hand
- Karate cards show batch and belt colour

### Retention
- **At-risk members**: members absent for 20 days or more, with call and WhatsApp buttons and a "send reminders" action
- **Inactive members**: no attendance for 30 days moves a member here automatically. Data is never deleted. Reactivate in one tap

### Attendance
- Gate scanner reads the member QR with the phone camera
- Quick check-in and check-out by roll number
- "Inside the gym now" list
- History with filters for date range, section and batch. Every correction needs a reason and is saved in an audit log
- Reports: total visits, average stay, hours trained, busiest hour, daily chart, attendance by batch, export to PDF and Excel

### Karate
- Students per belt colour (white to black)
- Karate money view: income, expenses and profit
- Batches with timings, coach, students and attendance
- Belt exams: schedule, record the result, full belt history, pass rate

### Machines
- Every machine has a record: photo, category, status (good, needs repair, broken)
- Purchase date, price, age, last and next service
- Issue history and repair cost. A finished repair is added to expenses automatically

### Finance
- **Fees**: billed, collected and pending totals. Receive, print or WhatsApp from each row
- **Receipts**: branded receipt with number, member, method and total. Download PDF, print or send on WhatsApp
- **Expenses**: logged by category and section (gym, karate, general), with monthly totals and Excel export
- **Profit report**: income, expenses, net profit and best month, gym and karate shown separately, export PDF and Excel
- **Member report**: total, new, active and inactive members, monthly admissions, retention and churn

### Admin
- **WhatsApp notifications**: pick an audience and a template, preview every message, then send. History shows queued, sent and failed
- **Settings**: gym profile and logo, timings, packages, attendance rules, auto-inactive, users and roles
- **Install as an app** (PWA): add to the home screen, with an offline app shell

## Rules that run by themselves

| Rule | What happens |
|---|---|
| Auto check-out | Visits left open are closed after the gym closes |
| Auto-inactive | No attendance for a month moves the member to the inactive list |
| Warnings | At-risk warnings start at day 20 and become final at day 27 |
| Monthly fees | Fee rows for each month are created automatically |
| Receipt numbers | Receipts are numbered in sequence (for example RC2026-00210) |
| Repair to expense | A finished machine repair becomes an expense |
