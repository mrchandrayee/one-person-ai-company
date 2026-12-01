# One Person AI Company — runnable UI reconstruction

This project recreates the dashboard concept shown in the supplied video. The video contains interface footage and narration, not readable source code, so this is an original frontend implementation based on the visible screens and workflows—not a recovery of the video's original source files.

## Requirements
- Node.js 18.18+ (Node 20 LTS recommended)
- npm

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (usually http://localhost:5173).

## Production build
```bash
npm run build
npm run preview
```

## What's included
- Dark, lime-accented command-center UI inspired by the video
- Overview dashboard with 56-agent orchestration visual, KPIs, live activity, trends, funnel and toolkit shortcuts
- Agent directory with search and department filters
- Navigation for CRM, Content Studio, Trend Research, Publishing, Inbox & Voice, Sales & Quotes, Buyers & Sellers, Analytics and Integrations
- Interactive task creation, pause/resume state, activity modal, notifications and responsive mobile navigation

## Demo data and limitations
All records and metrics are sample frontend data. Buttons and navigation demonstrate local UI behavior only. No real AI models, CRM, payments, social accounts, Twilio, Claude, MCP servers, databases or external APIs are connected. Add backend services and credentials before production use.
