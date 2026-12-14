---
title: TTC Transit Tracker
tagline: TTC arrivals and alerts, from live transit data
year: 2026
order: 1
group: coursework
context: TMU COE 892, Jan - Apr 2026
stack: [React, Vite, FastAPI, Python, Supabase, GitHub Actions]
cover: ../../../Images/TTC_tracker/DashboardPage.png
coverAlt: TTC Transit Tracker dashboard with live system information and arrivals
links:
  - { label: Source code, href: 'https://github.com/Minht30/TTC_Tracker' }
role: 'Built the front end and the API, and set up the deployment'
note: The app is no longer running, so there is no live link.
highlights:
  - 'A distributed system: a React and Vite front end, a FastAPI back end and a separate Python worker that ingested live GTFS-Realtime and static GTFS feeds into Supabase Postgres.'
  - '12+ REST API endpoints for alerts, arrivals, analytics and route or station detail.'
  - 'While it ran: Firebase Hosting for the front end, Render for the back end, and GitHub Actions for scheduled worker jobs and automated tests.'
  - 'Benchmarked data integrity across 50,000+ daily transit records with automated API test runs, and traced REST API inconsistencies back to their source through system logs.'
gallery:
  - { src: '../../../Images/TTC_tracker/DashboardPage.png', alt: 'TTC Transit Tracker dashboard with live system information and arrivals', caption: 'The live dashboard with system status and arrivals.' }
  - { src: '../../../Images/TTC_tracker/SubwayLines.png', alt: 'Subway line view with stations for each TTC line', caption: 'Browsing the subway lines and their stations.' }
  - { src: '../../../Images/TTC_tracker/Supabase table.png', alt: 'Supabase table of stored transit records', caption: 'The stored transit records behind the analytics.' }
---

A distributed transit app: a React and Vite front end, a FastAPI back end with 12+ REST endpoints, and a Python worker that ingested live TTC transit feeds into Supabase Postgres.
