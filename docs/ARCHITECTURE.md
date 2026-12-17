# Architecture

Gymora is one Next.js application backed by Supabase.

```
 Visitor (phone) -----\
 Owner / staff --------+--->  Next.js 15 app (Vercel)  --->  Supabase
 Member QR card ------/         public site                    Postgres
                                admission                      Auth
                                owner dashboard                Storage
                                gate scanner                   Row Level Security
```

## App

- **Framework:** Next.js 15 (App Router) with React 19 and TypeScript in strict mode
- **Route groups:** `(public)` for the website and admission, `(auth)` for login, `(dashboard)` for the owner area. Middleware keeps the dashboard behind login
- **UI:** Tailwind CSS and Framer Motion, with components grouped as landing, layout, dashboard, forms, cards, charts, attendance and ui
- **Hosting:** Vercel

### Pages

| Area | Pages |
|---|---|
| Public | home, admission, thank-you |
| Auth | login |
| Overview | dashboard |
| People | members, member profile, member card, add member, at-risk, inactive, online admissions |
| Karate | karate, batches, belts |
| Operations | attendance, gate scanner, attendance history, attendance reports, machines, machine detail |
| Finance | fees, receipt, expenses, profit report, member report |
| Admin | notifications, settings |

## Database (Supabase Postgres)

The database holds members, packages, batches, attendance, fees, expenses, machines, belt exams, online admissions, notifications and audit records. Every record belongs to one gym.

Important rules live in the database, close to the data, so they behave the same from every screen:

| Rule | Job |
|---|---|
| Scan handling | Turns a QR scan into an entry or an exit |
| Auto check-out | Closes visits left open after closing time |
| Auto-inactive | Moves members with no attendance for a month to inactive |
| Monthly fees | Creates the monthly fee rows |
| Numbering | Sequential receipt numbers and roll numbers |
| Repair to expense | Adds a finished repair to expenses |

## Security

- **Authentication:** Supabase Auth with email and password
- **Roles:** staff profiles carry a role, so owners, admins and trainers can be given different access
- **Row Level Security:** every table is protected so a gym only sees its own rows
- **Audit log:** attendance corrections and other sensitive changes are recorded with a reason
- **Public inputs:** the admission form is validated with Zod before anything is saved

## One product, many gyms

Every business record belongs to a gym. Name, logo, accent colour, packages and timings come from settings, so the same code can serve many gyms.

## Documents and QR

- QR codes are generated with `qrcode` and read at the gate with `html5-qrcode`
- Member cards, receipts and exports are rendered as PDF with `@react-pdf/renderer`
- Excel and CSV exports are available for reports and member lists

## Installable app

Gymora is a PWA. It can be added to the home screen and keeps an offline app shell, so the gate tablet opens fast.
