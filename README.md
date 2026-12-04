# FROGINALS EVENTS HQ — 2027

Independent event planning workspace for FROGINALS. This repository is separate from the existing X and Instagram planners.

## Current version

A static, browser-based MVP in `index.html` with:
- 2027 annual calendar and starter event radar
- Event creation, editing, filtering and status tracking
- Region coverage: USA, Europe, MENA, Africa, Asia and Online / Worldwide
- Partnership CRM with relationship stages
- Tasks and follow-ups
- Travel cost estimates
- Basic outcome metrics
- JSON backup export and import

## Run locally

Open `index.html` in a modern browser, or serve the repository with any static web server.

## Data and limitations

The MVP stores data in the browser's `localStorage`. It does not currently sync across devices, provide multi-user access, automatically discover events, send reminders, or validate event dates. Export backups regularly.

Starter event records are research leads, not guaranteed confirmed listings. Verify each date, venue, registration status and official organizer announcement before spending money or booking travel. Each record includes a verification-notes field for this workflow.

## Roadmap

1. Add durable backend storage and authentication.
2. Add event discovery and source verification workflow.
3. Add richer CRM contacts, notes, meetings and follow-up reminders.
4. Add event briefing pages, participation modes and budget approvals.
5. Add calendar feeds, notifications and reporting.

## Independence

Do not reuse or modify the X Planner or Instagram Planner storage, credentials, Worker, or deployment as part of this application.