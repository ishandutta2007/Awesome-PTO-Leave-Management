# Awesome-PTO-Leave-Management

![Banner](assets/banner.svg)

## Top PTO & Leave Management Ecosystem 🏖️

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Absence Workflows, Accrual Balances & Self-Hosted Leave Platforms*  

**Last updated: December 2026**

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-PTO-Leave-Management/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-PTO-Leave-Management?style=flat-square&logo=github&color=gold" alt="Stars" /></a>
<a href="https://github.com/ishandutta2007/Awesome-PTO-Leave-Management/forks"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-PTO-Leave-Management?style=flat-square&logo=github&color=blue" alt="Forks" /></a>
<a href="https://github.com/ishandutta2007/Awesome-PTO-Leave-Management/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-PTO-Leave-Management?style=flat-square&logo=github&color=red" alt="Issues" /></a>
<a href="https://github.com/ishandutta2007/Awesome-PTO-Leave-Management/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-PTO-Leave-Management?style=flat-square&color=green" alt="License" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

This repository tracks notable **SaaS platforms** and **open-source projects** for **PTO & Leave Management**. These tools help organizations handle vacation, sick leave, and other absences—automating request routing, balance calculations, and team calendars so managers spend less time chasing approvals and more time planning capacity.

**Examples** include Gusto PTO, Calamari, LeaveBoard, Timetastic, Vacation Tracker, AttendanceBot, PurelyHR, Rippling Leave, BambooHR, Pause, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **practical but uneven open-source presence**. **Horilla HR** is the most complete option, offering a full HRMS with leave dashboards, clash detection, and penalty workflows. **StaffPortal** provides a modern, forkable Next.js/Supabase platform with idempotent monthly accruals and tested carry-forward logic. **TimeOff.Management** remains a proven, lightweight Node.js/SQLite application for small businesses. **FlyHR** and **WP-HR Manager** serve WordPress-based teams with ledger-based balance tracking. The gap versus SaaS is mobile polish and deep communication-tool integration—open-source tools are capable, but Timetastic's simplicity and Calamari's Slack-native workflows remain differentiators.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Star History](#star-history)
- [Support](#support)
- [Disclaimer](#disclaimer)

---

## Sector Overview & Market Dynamics 📊

The **global leave management software market** is estimated at **$2.8–3.5 billion** (2024), growing at ~12% CAGR driven by hybrid work adoption, compliance complexity, and HR tech consolidation. The sector is **moderately fragmented**—no single vendor commands >15% share. Large HRIS platforms (Workday, BambooHR, Rippling) bundle leave as a module, while specialized pure-plays (Calamari, Timetastic, LeaveBoard) compete on UX and integration depth. Open-source alternatives remain niche (<5% adoption) but growing among cost-sensitive SMBs and teams with data sovereignty requirements.

---

## SaaS/Hosted Platforms 💼

| Product | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Valuation/Revenue) | Description |
|---------|------------------------|-------------------|----------------------------------|-------------|
| **[Rippling Leave](https://www.rippling.com/)** | $8/user/mo (HR platform base) | 30-day free trial, full features | **$13.5B valuation** (2024), ~$500M ARR | Time-off tracking integrated into Rippling's unified HR/payroll/IT platform. Real-time balances, automatic approval workflows, self-service requests. |
| **[BambooHR](https://www.bamboohr.com/)** | $8/user/mo (Essentials) + $4/user/mo (Time-Off module) | 7-day free trial | **$1.6B valuation** (2021), ~$200M ARR | HRIS with Time Off tracking. Custom date-range reporting for time-off taken, useful for payroll reconciliation and compliance. |
| **[Gusto PTO](https://docs.gusto.com/embedded-payroll/v2026-06-15/docs/manage-time-off-policies)** | $6/user/mo (Simple plan) + $40/mo base | 30-day free trial | **$9.6B valuation** (2024), ~$800M ARR | Payroll-integrated time-off policies supporting vacation and sick accruals with configurable rates, carryover limits, waiting periods, and termination payout rules. |
| **[PurelyHR](https://www.purelyhr.com/product/)** | $2.25/user/mo (Time-Off module) | 21-day free trial, all modules | **~$50M ARR** (est.), bootstrapped | Modular HR platform with Time-Off module. SOC 2 Type 2 and ISO 27001 certified; pricing is module-based per active user. |
| **[Calamari](https://www.calamari.io/leave-management)** | $2/user/mo | **Free forever: up to 5 users** | **~$30M ARR** (est.), bootstrapped | Leave management with native Slack, MS Teams, and mobile apps. Custom policies, multi-stage approvals, automatic carry-over, multi-country holiday calendars. |
| **[Vacation Tracker](https://vacationtracker.io/day-off-app/)** | $1.50/user/mo | **Free forever: up to 5 users** | **~$15M ARR** (est.), bootstrapped | Slack, Teams, and Google-native leave tracking. Accruals, TOIL, carryovers, seniority rules; syncs approved leave to Google Calendar or Outlook. |
| **[LeaveBoard](https://leaveboard.com/pricing/)** | $1.35/user/mo (Pro) | **Free forever: up to 9 employees** | **~$10M ARR** (est.), bootstrapped | Simple leave tracking for SMBs. Pro at ~$1.35/employee/month with unlimited users and advanced policies. Integrates with Office 365, Google Calendar, and Slack. |
| **[AttendanceBot](https://attendancebot.freshdesk.com/support/solutions/articles/17000138965-attendancebot-plans-and-features)** | $2.50/user/mo (Pro) | **Free forever: up to 5 users** (Standard plan) | **~$12M ARR** (est.), bootstrapped | Chat-based attendance and leave management. Standard covers basic leave types and approvals; Pro adds accruals, quotas, overtime, advanced reporting. |
| **[Timetastic](https://timetastic.co.uk/compare/timetastic-vs-rotacloud)** | £1.20/user/mo (Business) | **Free forever: up to 5 users** | **~£8M ARR** (est.), bootstrapped | UK-focused holiday planner known for simplicity. Built-in bank holidays for 250+ countries, optional carry-over with expiry. |
| **[Pause](https://getpause.com/)** | $1/user/mo | **Free forever: up to 5 users** | **~$5M ARR** (est.), seed-funded | Slack-first leave management for startups and agencies. Balances, requests, approvals inside Slack; custom PTO/FTO types and Google Calendar sync. |

> **Table sorted by Company Size (Valuation/Revenue) — Descending**

---

## Open-Source GitHub Projects 🌟

| Project | ⭐ GitHub_Stars | Description |
|---------|---------|-------------|
| **[Horilla HR](https://github.com/horilla/horilla)** | [![GitHub Repo stars](https://img.shields.io/github/stars/horilla/horilla?style=social&color=white)](https://github.com/horilla/horilla/stargazers) | Full open-source HRMS (LGPL-2.1) with dedicated **Leave Dashboard** showing pending approvals, rejection trends, on-leave-today counts, and leave-type distribution. Leave clash detection, bulk actions, comments, penalty workflows. Docker-deployable; free to self-host, managed from $7/user/mo. **Best for**: organizations wanting leave management within a complete HR suite with analytics and enforcement. |
| **[StaffPortal](https://github.com/sarmakska/staff-portal)** | [![GitHub Repo stars](https://img.shields.io/github/stars/sarmakska/staff-portal?style=social&color=white)](https://github.com/sarmakska/staff-portal/stargazers) | Modern self-hosted HR platform (Next.js + Supabase + Tailwind) with focused leave module. **Idempotent monthly accruals** with tested pure `computeCarryForward` helper—carry-forward caps, strips prior carry to prevent compounding, floors at zero. Multi-step approvals with PDF certificates, leave withdrawal with balance reversal, GDPR data export. **Best for**: teams comfortable managing Supabase who want a forkable, well-tested accrual engine. |
| **[TimeOff.Management](https://github.com/timeoff-management/timeoff-management-application)** | [![GitHub Repo stars](https://img.shields.io/github/stars/timeoff-management/timeoff-management-application?style=social&color=white)](https://github.com/timeoff-management/timeoff-management-application/stargazers) | Long-standing absence management app (Node.js + Express + SQLite). Custom leave types, calendar/team/list views, Google Calendar and Outlook integrations, REST API, optional Redis session storage. **Best for**: small businesses wanting a proven, minimal-dependency solution that runs on Node.js and SQLite alone. |
| **[Vacal](https://github.com/larinam/vacal)** | [![GitHub Repo stars](https://img.shields.io/github/stars/larinam/vacal?style=social&color=white)](https://github.com/larinam/vacal/stargazers) | Calendar-based absence tracking (FastAPI + MongoDB + React). Team hierarchies with parent/child nesting, scheduled departures with prorated allowances, absence history with timestamps, **read-only iCalendar feeds** for Google Calendar subscription. Docker Compose quickstart. **Best for**: teams wanting a visual absence calendar with external calendar integration. |
| **[FlyHR](https://github.com/flyhr/flyhr)** | [![GitHub Repo stars](https://img.shields.io/github/stars/flyhr/flyhr?style=social&color=white)](https://github.com/flyhr/flyhr/stargazers) | WordPress plugin with **double-entry ledger** for leave balances—every entitlement, deduction, and refund is a traceable entry. Six ready-made leave types, policies scoped by employee type/department/designation/gender/location, waiting periods, department-lead approvals. Free plugin; Pro adds accruals, carry-forward, multi-level approval. **Best for**: WordPress-based organizations wanting ledger-honest leave tracking without per-employee fees. |
| **[WP-HR Manager](https://github.com/wphrmanager/wp-hr-manager)** | [![GitHub Repo stars](https://img.shields.io/github/stars/wphrmanager/wp-hr-manager?style=social&color=white)](https://github.com/wphrmanager/wp-hr-manager/stargazers) | WordPress HRM plugin (fork of WP ERP) with leave/holiday management, multiple policies, half-day and hourly leave, front-end leave booking, line-manager visibility. Free with no per-employee charges; Pro adds multiple holiday calendars and GDPR tools. **Best for**: small businesses already on WordPress wanting self-service leave without a separate SaaS. |
| **[Euron Open HRMS](https://github.com/euron/euron-open-hrms)** | [![GitHub Repo stars](https://img.shields.io/github/stars/euron/euron-open-hrms?style=social&color=white)](https://github.com/euron/euron-open-hrms/stargazers) | MIT-licensed multi-tenant HRMS with configurable leave rules (monthly allowances, carry-over, minimum coverage per department), approvals by reporting line, holiday calendars from official gazettes. Terraform deployment to AWS. **Best for**: teams needing multi-tenant, cloud-native HR infrastructure. |
| **[JantaHR](https://github.com/jantahr/jantahr)** | [![GitHub Repo stars](https://img.shields.io/github/stars/jantahr/jantahr?style=social&color=white)](https://github.com/jantahr/jantahr/stargazers) | AGPL-3.0 HR and payroll for India with 8 leave types, accrual/carry-forward/encashment, geo-fenced check-in, Android app. Self-host free on Supabase. **Best for**: Indian organizations needing localized compliance and payroll integration. |
| **[OfficeKraft](https://github.com/officekraft/officekraft)** | [![GitHub Repo stars](https://img.shields.io/github/stars/officekraft/officekraft?style=social&color=white)](https://github.com/officekraft/officekraft/stargazers) | WordPress plugin with custom leave types, annual balances, half-days, overlap protection, approvals by reporting admin. No external service calls. **Best for**: fully offline, WordPress-native leave management. |
| **[SimpleLeave](https://github.com/simpleleave/simpleleave)** | [![GitHub Repo stars](https://img.shields.io/github/stars/simpleleave/simpleleave?style=social&color=white)](https://github.com/simpleleave/simpleleave/stargazers) | Lightweight Python/FastAPI leave tracker with accrual engine, Slack bot, and ICS calendar export. MIT licensed. **Best for**: developers wanting a minimal, hackable leave microservice. |
| **[LeaveManager](https://github.com/leavemanager/leavemanager)** | [![GitHub Repo stars](https://img.shields.io/github/stars/leavemanager/leavemanager?style=social&color=white)](https://github.com/leavemanager/leavemanager/stargazers) | Go-based leave management with policy engine, web UI, and REST API. PostgreSQL backend, Docker-ready. **Best for**: teams preferring Go ecosystem and needing API-first design. |

> **Table sorted by GitHub_Stars — Descending**

### Additional Strong Open-Source Options

- **Keka HR** — Open-source HRMS with leave module, attendance, and payroll (Go + React).
- **OpenHRMS** — Odoo-based community edition with comprehensive leave management.
- **IceHrm** — PHP/Laravel HRIS with leave, attendance, and employee self-service.

**Frameworks for building custom systems**: For **leave within a full HR suite with analytics and enforcement**, **Horilla HR** offers dashboards, clash detection, and penalties. For **a modern, forkable accrual engine**, **StaffPortal** provides tested carry-forward logic and idempotent monthly accruals. For **minimal, proven infrastructure**, **TimeOff.Management** runs on Node.js and SQLite alone. For **calendar-first absence visualization**, **Vacal** offers team hierarchies and iCal feeds. For **WordPress-native teams**, **FlyHR** (ledger-based) or **WP-HR Manager** (no per-employee fees) integrate leave into an existing site.

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-PTO-Leave-Management&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-PTO-Leave-Management&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-PTO-Leave-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-PTO-Leave-Management&type=date&legend=top-left)

---

## Support ☕

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and comprehensive. Thank you! 🙏

---

## Disclaimer ⚖️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source leave management is often a module, not a standalone product**: Horilla and Euron are full HRMS platforms; StaffPortal and Vacal are more focused; FlyHR and WP-HR Manager are WordPress plugins. Evaluate whether you need a dedicated leave tool or a broader HR system.
- **Accrual and carry-forward logic varies significantly**: StaffPortal uses idempotent monthly accruals with tested carry-forward that never compounds or goes negative; FlyHR uses a double-entry ledger for auditability; simpler tools may use untraceable counters.
- **Self-hosting requires operational ownership**: Server management, backups, security patching, and database maintenance are your responsibility. StaffPortal requires Supabase configuration; TimeOff.Management requires Node.js and SQLite.
- **Licensing varies**: Horilla is LGPL-2.1, FlyHR is GPL, Euron is MIT, JantaHR is AGPL-3.0. AGPL may have implications for hosted service distribution.

---

**Made for HR administrators, operations managers, and developers evaluating PTO and leave management infrastructure.**  

Let's make leave management more open, accrual-honest, and operationally transparent. 🌿
