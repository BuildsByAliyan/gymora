# User flow

## A new member, from first visit to monthly reports

1. **Visit.** A person opens the website on a phone and sees programs, timings and plans.
2. **Apply.** They fill in the 3-step online form. Nothing is paid online.
3. **Approve.** The gym calls or WhatsApps the applicant. The owner approves the application in the dashboard. Approving creates the member and the roll number.
4. **Pay and card.** The fee is paid at the gym front desk. The QR member card is printed.
5. **Train.** The card is scanned at the gate. Entry and exit are logged.
6. **Track.** Fees, attendance and profit update by themselves.

```
Website  ->  Online form  ->  Owner inbox  ->  Pay at gym  ->  QR card  ->  Gate scan  ->  Reports
```

## The online form in three steps

| Step | What the applicant does |
|---|---|
| 1. Personal | Name, phone and basic details |
| 2. Program | Chooses Gym or Karate, sees the package and price, picks timing and start date |
| 3. Photo and confirm | Adds an optional photo, checks every detail, sends the application |

After sending, a thank-you page explains the next steps and offers a printable admission form with two copies: one for the gym and one for the member.

## A day at the gate

1. The member scans the QR card with the gate scanner.
2. The first scan of the day is the **entry**. A later scan is the **exit**.
3. The dashboard shows who is inside the gym right now.
4. If a member forgets to scan, staff can correct the time in Attendance history. Each correction needs a reason and is saved in the audit log.
5. Visits left open are closed automatically after closing time.

## Keeping the member list clean

```
Day 0-19   Active
Day 20     Warning (at-risk list)
Day 27     Final warning
Day 30     Moves to the inactive list automatically
Anytime    Owner can reactivate in one tap
```

No data is ever deleted. An inactive member keeps all fees and attendance history.

## Paying a fee

1. Open the member profile and tap an unpaid month in the 12-month grid (or use the Fees page).
2. Choose the payment method and receive the fee.
3. A numbered receipt is created. Print it, download the PDF or send it on WhatsApp.
4. Income and profit reports update at once.

## Who can do what

The dashboard needs a login. Staff accounts have a role (owner, admin or trainer), and the database allows each gym to see only its own data. Everything else on the site is public.
