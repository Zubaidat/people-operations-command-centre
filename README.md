# People Operations Command Centre

An API-connected orchestration platform that replaced spreadsheets, manual emails, and one-off scripts with a single system of record and action for a distributed workforce.

## The Problem

People Operations for a global, remote-first team of 200+ people across 30+ countries was running on scattered tools: one system as the HR source of truth, task tracking in another, communication across several more. Onboarding a single hire meant manually touching 6+ systems in sequence. Offboarding meant remembering to reverse all of it, correctly, under time pressure.

## The Solution

A central platform that reads from the company's HRIS as the single source of truth, and orchestrates every downstream system through their APIs — provisioning, communications, scheduling, and reporting all triggered from one place instead of copy-pasted between tools by hand.

```
HRIS (source of truth)
      ↓
People Operations Command Centre
      ↓
Onboarding · PTO · Payroll Prep · Performance · Documentation
      ↓
Chat · Calendar · Finance · Internal Systems
      ↓
AI Communication Layer
```

## Modules

**Lifecycle — Onboarding & Offboarding**
13–18 automated provisioning steps per hire across communication, project management, and productivity tools. Offboarding reverses the equivalent steps with a full audit trail. High-privilege system access is deliberately kept as a manual, audited step rather than automated.

**Timesheets, Productivity & Payroll**
Automated timesheet reminders, PTO-aware productivity monitoring, and an auto-generated payroll working document each pay cycle — pulled directly from the HRIS with no manual compilation.

**Recruiting Automation**
Reads recruiter calendars on a schedule, classifies interview activity, and keeps a live recruiting scorecard updated automatically. Detects incoming new hires and auto-creates onboarding kickoff events, deduplicated so nothing double-fires.

**Email Continuity**
Sources real leave data from the HRIS, auto-forwards a departing or on-leave employee's email to their manager the day leave starts, and self-reverts the moment they return — covering multiple worker classifications.

**24/7 Background Automation**
A scheduler runs contract status checks, reminders, monitoring, and sync jobs continuously with no manual trigger required.

**People & Company Health**
Real-time workforce roster and headcount trends, automated recognition messages (birthdays, anniversaries).

**Letters & Verification**
Self-service employment verification and reference letter generation for current and former employees, auto-suggesting content based on role and purpose, with review before sending.

## Before → After

| Before | After |
|---|---|
| Manually copy new hire details between systems | Signed contract triggers the platform automatically |
| Create accounts and invite to each tool separately | All provisioning steps execute in sequence |
| Schedule kickoff calls manually | Welcome message, kickoff call, and tasks generated automatically |
| 2–3 hours of manual work per hire | People Ops reviews completed steps in one dashboard |

**Result:** onboarding time per hire went from 2–3 hours across multiple tools to under 5 minutes of oversight.

## Lessons Learned

**Dry-run mode should have been built first.** I built the live provisioning flow before the preview mode, and early testing caused unintended real actions during development. Dry-run is now the default; production execution requires explicit confirmation.

**One failed step should never block the rest.** Early versions stopped an entire onboarding flow if a single API call failed. I rebuilt error handling so each step runs independently — resilience has to be designed in, not patched on.

**The audit trail became more valuable than the dashboard.** I originally built the activity log as an afterthought. It ended up being one of the most-used parts of the system, because every compliance question and payroll discrepancy became resolvable through it.

**One clean test doesn't prove company-wide coverage.** Before rolling out email continuity, I spot-checked real records across different worker types instead of trusting the logic looked correct on paper — actual usage varied far more than a single test case would have revealed.

**Scope down before you build.** The original ask for email continuity was much bigger than what I built first. I narrowed it to the highest-confidence slice — active-leave forwarding — instead of trying to solve every offboarding scenario in one pass.

## Stack

API orchestration · scheduled background jobs · HRIS integration · workspace/communication tool APIs · project management tool APIs · secure remote access
