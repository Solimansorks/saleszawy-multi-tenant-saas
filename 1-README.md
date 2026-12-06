# Saleszawy: multi-tenant sales platform (case study)

Live: https://saleszawy.com

This repository holds the write-up and screenshots only. The source code is private.

## Problem
Sales teams run on spreadsheets, personal WhatsApp numbers and hand-written quotes. Leads get lost, replies are late, and managers cannot see where a deal stalled.

## What it does
- CRM for leads and deals, with automatic lead distribution between sales staff
- WhatsApp hub for shared company conversations, bulk messages and voice notes
- Soli AI assistant that summarizes conversations and suggests replies (OpenAI, Groq and DeepSeek models)
- Deal Room: interactive quotes with e-signature and direct payment
- Sales tree and commissions: branches, team leads, KPI-based commission calculation
- B2B lead finder by sector and city
- Every company works on its own subdomain with its own data
- Arabic documentation site for company admins and employees

## Architecture
- Multi-tenant, database per tenant, with domain and subdomain routing (stancl/tenancy)
- Real-time updates over WebSockets (Laravel Reverb)
- Redis for cache and queues, API authentication with Sanctum
- PDF quotes (DomPDF) and Excel exports

## Stack
Laravel 12, PHP, Vue with Inertia, Redis, Laravel Reverb, Sanctum, Twilio SDK, DomPDF, Maatwebsite Excel

## Scale
55+ companies run on the platform.

## Screenshots
Public pages only. No customer data. The dashboard picture is the product mockup from the marketing page, so its names and numbers are sample data.

![Home page](home.png)
![Dashboard mockup on the home page](dashboard-mockup.png)
![Feature overview](features.png)
![Documentation site](documentation.png)

## Author
Mohamed Soliman, Senior Laravel Developer. [LinkedIn](https://www.linkedin.com/in/mohamed-soliman-laravel)
