# Tech stack

| Area | Tool | Why |
|---|---|---|
| Framework | Next.js 15 (App Router) | Server rendering for a fast public site and one codebase for the dashboard |
| UI library | React 19 | Components for the site, dashboard and forms |
| Language | TypeScript (strict) | Fewer bugs in money and attendance logic |
| Styling | Tailwind CSS | A consistent dark + lime theme, quick to build |
| Motion | Framer Motion | Smooth transitions |
| Backend | Supabase | Postgres, authentication, storage and Row Level Security in one place |
| Charts | Recharts | Income, expenses, attendance and member charts |
| QR | qrcode, html5-qrcode | Make the card QR and scan it at the gate with the camera |
| PDF | @react-pdf/renderer | Member cards, receipts and report exports |
| Forms | React Hook Form, Zod | Fast forms with strict validation (phone, CNIC, admission) |
| App feel | PWA | Install on the home screen, offline app shell |
| Hosting | Vercel | Simple deploys for Next.js |

## Why this stack

- **One language end to end.** TypeScript everywhere keeps the project easy to maintain for a small team.
- **Database rules.** Important rules (auto-inactive, auto check-out, receipt numbers) live in SQL functions, so they run the same way no matter which screen triggers them.
- **Safe by default.** Row Level Security protects data at the database, not only in the UI.
- **Cheap to run.** A single gym fits comfortably in the free or low tiers of Vercel and Supabase.
