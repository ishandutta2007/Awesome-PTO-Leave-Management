# Awesome-PTO-Leave-Management

# Top PTO & Leave Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Absence Workflows, Accrual Balances & Self-Hosted Leave Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **PTO & Leave Management**. These tools help organizations handle vacation, sick leave, and other absences—automating request routing, balance calculations, and team calendars so managers spend less time chasing approvals and more time planning capacity.

**Examples** include Gusto PTO, Calamari, LeaveBoard, Timetastic, Vacation Tracker, AttendanceBot, PurelyHR, Rippling Leave, BambooHR, Pause, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **practical but uneven open-source presence**. **Horilla HR** is the most complete option, offering a full HRMS with leave dashboards, clash detection, and penalty workflows . **StaffPortal** provides a modern, forkable Next.js/Supabase platform with idempotent monthly accruals and tested carry-forward logic . **TimeOff.Management** remains a proven, lightweight Node.js/SQLite application for small businesses . **FlyHR** and **WP-HR Manager** serve WordPress-based teams with ledger-based balance tracking . The gap versus SaaS is mobile polish and deep communication-tool integration—open-source tools are capable, but Timetastic's simplicity and Calamari's Slack-native workflows remain differentiators.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Gusto PTO](https://docs.gusto.com/embedded-payroll/v2026-06-15/docs/manage-time-off-policies)**  
  Payroll-integrated time-off policies supporting vacation and sick accruals with configurable rates (per hour paid, per pay period, etc.), carryover limits, waiting periods, and termination payout rules. Balances sync with pay runs for automatic deduction .

- **[Calamari](https://www.calamari.io/leave-management)**  
  Leave management with native Slack, MS Teams, and mobile apps. Supports custom policies, multi-stage approvals, automatic carry-over, and multi-country holiday calendars. Free for 5 users; paid from ~$2/employee/month .

- **[LeaveBoard](https://leaveboard.com/pricing/)**  
  Simple leave tracking for SMBs. Free tier for up to 9 employees; Pro at ~$1.35/employee/month with unlimited users and advanced policies. Integrates with Office 365, Google Calendar, and Slack .

- **[Timetastic](https://timetastic.co.uk/compare/timetastic-vs-rotacloud)**  
  UK-focused holiday planner known for simplicity. Leave & Absence plans from £1.20/user/month (Business) to £2.00 (Pro with insights and MS Teams integration). Built-in bank holidays for 250+ countries and optional carry-over with expiry .

- **[Vacation Tracker](https://vacationtracker.io/day-off-app/)**  
  Slack, Teams, and Google-native leave tracking. Supports accruals, TOIL, carryovers, and seniority rules; syncs approved leave to Google Calendar or Outlook .

- **[AttendanceBot](https://attendancebot.freshdesk.com/support/solutions/articles/17000138965-attendancebot-plans-and-features)**  
  Chat-based attendance and leave management. Standard plan covers basic leave types and approvals; Pro adds accruals, quotas, overtime, and advanced reporting; Premium adds TOIL, probation periods, and shift swaps .

- **[PurelyHR](https://www.purelyhr.com/product/)**  
  Modular HR platform with a Time-Off module. SOC 2 Type 2 and ISO 27001 certified; pricing is module-based per active user, with a 21-day free trial .

- **[Rippling Leave](https://www.rippling.com/)**  
  Time-off tracking integrated into Rippling's unified HR/payroll platform. Real-time balances, automatic approval workflows, and self-service requests; starts at ~£7/user/month for HR basics .

- **[BambooHR](https://www.bamboohr.com/product-updates/date-range-custom-reports/)**  
  HRIS with Time Off tracking. Recent update adds custom date-range reporting for time-off taken, useful for payroll reconciliation and compliance .

- **[Pause](https://getpause.com/)**  
  Slack-first leave management for startups and agencies. Balances, requests, and approvals handled inside Slack; custom PTO/FTO types and Google Calendar sync. Starts at ~$1/employee/month .

## Open-Source GitHub Projects

- **[Horilla HR](https://www.horilla.com/blogs/understanding-every-leave-dashboard-component-in-horilla-hrms/)**  
  Full open-source HRMS (LGPL-2.1) with a dedicated **Leave Dashboard** showing pending approvals, rejection trends, on-leave-today counts, and leave-type distribution. The Leave Requests page includes **leave clash detection** (flags overlapping absences), bulk actions, comments, and penalty workflows . Docker-deployable; free to self-host, managed from $7/user/month. **Best for**: organizations wanting leave management within a complete HR suite with analytics and enforcement.

- **[StaffPortal](https://github.com/sarmakska/staff-portal)**  
  Modern self-hosted HR platform (Next.js + Supabase + Tailwind) with a focused leave module. Key feature: **idempotent monthly accruals** with a tested pure `computeCarryForward` helper—carry-forward caps, strips prior carry to prevent compounding, and floors at zero so over-spent balances never produce negative days . Multi-step approvals with PDF certificates, leave withdrawal with balance reversal, and GDPR data export. **Best for**: teams comfortable managing Supabase who want a forkable, well-tested accrual engine.

- **[TimeOff.Management](https://github.com/timeoff-management/timeoff-management-application)**  
  Long-standing absence management app (Node.js + Express + SQLite). Custom leave types, calendar/team/list views, Google Calendar and Outlook integrations, REST API, and optional Redis session storage. ~922 GitHub stars . **Best for**: small businesses wanting a proven, minimal-dependency solution that runs on Node.js and SQLite alone.

- **[Vacal](https://github.com/larinam/vacal)**  
  Calendar-based absence tracking (FastAPI + MongoDB + React). Team hierarchies with parent/child nesting, scheduled departures with prorated allowances, absence history with timestamps, and **read-only iCalendar feeds** for Google Calendar subscription. Docker Compose quickstart . **Best for**: teams wanting a visual absence calendar with external calendar integration.

- **[FlyHR](https://flyhr.co/blog/introducing-flyhr/)**  
  WordPress plugin with **double-entry ledger** for leave balances—every entitlement, deduction, and refund is a traceable entry. Six ready-made leave types, policies scoped by employee type/department/designation/gender/location, waiting periods, and department-lead approvals. Free plugin; Pro adds accruals, carry-forward, and multi-level approval . **Best for**: WordPress-based organizations wanting ledger-honest leave tracking without per-employee fees.

- **[WP-HR Manager](https://en-gb.wordpress.org/plugins/wp-hr-manager/)**  
  WordPress HRM plugin (fork of WP ERP) with leave/holiday management, multiple policies, half-day and hourly leave, front-end leave booking, and line-manager visibility. Free with no per-employee charges; Pro adds multiple holiday calendars and GDPR tools . **Best for**: small businesses already on WordPress wanting self-service leave without a separate SaaS.

### Additional Strong Open-Source Options

- **Euron Open HRMS** — MIT-licensed multi-tenant HRMS with configurable leave rules (monthly allowances, carry-over, minimum coverage per department), approvals by reporting line, and holiday calendars from official gazettes. Terraform deployment to AWS .
- **JantaHR** — AGPL-3.0 HR and payroll for India with 8 leave types, accrual/carry-forward/encashment, geo-fenced check-in, and Android app. Self-host free on Supabase .
- **OfficeKraft** — WordPress plugin with custom leave types, annual balances, half-days, overlap protection, and approvals by reporting admin. No external service calls .

**Frameworks for building custom systems**: For **leave within a full HR suite with analytics and enforcement**, **Horilla HR** offers dashboards, clash detection, and penalties . For **a modern, forkable accrual engine**, **StaffPortal** provides tested carry-forward logic and idempotent monthly accruals . For **minimal, proven infrastructure**, **TimeOff.Management** runs on Node.js and SQLite alone . For **calendar-first absence visualization**, **Vacal** offers team hierarchies and iCal feeds . For **WordPress-native teams**, **FlyHR** (ledger-based) or **WP-HR Manager** (no per-employee fees) integrate leave into an existing site .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source leave management is often a module, not a standalone product**: Horilla and Euron are full HRMS platforms ; StaffPortal and Vacal are more focused ; FlyHR and WP-HR Manager are WordPress plugins . Evaluate whether you need a dedicated leave tool or a broader HR system.
- **Accrual and carry-forward logic varies significantly**: StaffPortal uses idempotent monthly accruals with tested carry-forward that never compounds or goes negative ; FlyHR uses a double-entry ledger for auditability ; simpler tools may use untraceable counters.
- **Self-hosting requires operational ownership**: Server management, backups, security patching, and database maintenance are your responsibility. StaffPortal requires Supabase configuration ; TimeOff.Management requires Node.js and SQLite .
- **Licensing varies**: Horilla is LGPL-2.1 , FlyHR is GPL , Euron is MIT , JantaHR is AGPL-3.0 . AGPL may have implications for hosted service distribution.

---

**Made for HR administrators, operations managers, and developers evaluating PTO and leave management infrastructure.**  
Let's make leave management more open, accrual-honest, and operationally transparent.
