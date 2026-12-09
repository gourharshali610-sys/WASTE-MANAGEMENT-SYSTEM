# Smart AI Waste Segregation, Automated Sorting & Audit System

> *Smarter Bins, Cleaner Tomorrow.*

Smart AI Waste Segregation, Automated Sorting & Audit System is a college IoT minor project (Team **Zeroth Loop**, Prestige Institute of Engineering, Management and Research, Indore). It is a smart dustbin that identifies waste with AI, routes it into the right compartment, and reports fill levels on a live web dashboard.

**Live website:** https://fabulous-marigold-f82c81.netlify.app
**Source code:** https://github.com/gourharshali610-sys/WASTE-MANAGEMENT-SYSTEM

---

## Table of contents

1. [Project overview](#project-overview)
2. [Features](#features)
3. [Tech stack](#tech-stack)
4. [How the system fits together](#how-the-system-fits-together)
5. [Folder structure](#folder-structure)
6. [Getting started](#getting-started)
7. [Environment variables](#environment-variables)
8. [Scripts](#scripts)
9. [Deployment](#deployment)
10. [Team](#team)
11. [Contributing](#contributing)

---

## Project overview

Most dustbins rely on people to choose the right compartment, and most people get it wrong. Mixed waste is hard to recycle, and nobody knows a bin is full until it overflows.

Smart AI Waste Segregation, Automated Sorting & Audit System tackles this with a retrofit smart bin:

1. An **IR sensor** notices that an item was dropped in.
2. An **ESP32-CAM** takes a photo.
3. An **AI classifier** decides the waste type: plastic, metal, paper or wet.
4. A **servo flap** guides the item into the matching compartment.
5. **Ultrasonic sensors** report how full each compartment is, and everything is shown on a **website and host dashboard**.

This repository contains the **website, host dashboard, database setup, device API and example ESP32 firmware**.

## Features

- Public website: Home, How It Works, Features, Project Video, About
- Individual login (email OTP) for visitors
- Host login (email OTP, only for authorised hosts) with a live dashboard:
  - fill level for each of the four bins (plastic, metal, paper, wet)
  - waste-type counts and history charts, CSV export
  - alerts for full bins, offline devices and sensor errors
- Secure device API: ESP32 and the AI classifier send readings to one HTTPS endpoint
- Row Level Security: the database returns no private data to non-hosts
- Demo mode so the dashboard layout can be previewed without any backend

## Tech stack

| Area | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite |
| Styling and UI | Tailwind CSS, Lucide icons, Recharts |
| Routing | React Router 6 |
| Backend and auth | Supabase (Auth with email OTP, PostgreSQL, Row Level Security, Edge Function) |
| Visitor emails | EmailJS |
| AI classifier | Python model served from Google Colab (FastAPI + ngrok) |
| Hardware | ESP32-CAM, IR proximity sensor, HC-SR04 ultrasonic sensors, servo motor |
| Hosting | Netlify (Vercel also supported) |

## How the system fits together

```
 Smart bin (ESP32-CAM, IR, HC-SR04, servo)
        │  readings over HTTPS
        ▼
 Supabase Edge Function  ──►  PostgreSQL (RLS)  ──►  Host dashboard (React)
                                                          ▲
 AI classifier (Colab FastAPI + ngrok) ───────────────────┘
        live sorting results and 4-bin telemetry
```

The dashboard can read from two sources: the Supabase database (real device data) or the Colab API (live AI sorting). The device API is documented in [`docs/IOT_API.md`](docs/IOT_API.md).

## Folder structure

```
.
├── public/                      static files (project video, poster, favicon, SPA redirects)
├── src/
│   ├── config/project.ts        all editable website content (team, features, video)
│   ├── context/AuthContext.tsx  visitor and host authentication logic
│   ├── pages/                   Home, About, logins, host dashboard, 404
│   ├── components/              navbar, footer, video player, OTP input, dashboard panels
│   ├── lib/                     data sources (Supabase, Colab, demo), status logic, CSV export
│   ├── App.tsx                  routes
│   └── main.tsx                 app entry point
├── supabase/
│   ├── schema.sql               tables, security rules, helper functions
│   ├── setup_examples.sql       host, device and bin setup statements
│   └── functions/ingest-reading server-side endpoint used by devices
├── firmware/esp32_ingest/       example ESP32 sketch (copy secrets.h.example to secrets.h)
├── docs/
│   ├── IOT_API.md               device API reference
│   └── SETUP.md                 detailed setup guide (Supabase, EmailJS, ESP32, deploy)
├── .env.example                 environment variable template
├── package.json                 scripts and dependencies
└── vite.config.ts               Vite configuration
```

## Getting started

**Requirements:** [Node.js](https://nodejs.org) 18 or newer and [Git](https://git-scm.com).

```bash
# 1. Clone the repository
git clone https://github.com/gourharshali610-sys/WASTE-MANAGEMENT-SYSTEM.git
cd WASTE-MANAGEMENT-SYSTEM

# 2. Install dependencies
npm install

# 3. Create your environment file
cp .env.example .env        # on Windows: copy .env.example .env

# 4. Start the development server
npm run dev                 # opens at http://localhost:5173
```

Without any further setup you already get the public pages. To preview the dashboard with sample data, set `VITE_DEMO_MODE=true` in `.env`; everything is then labelled **DEMO DATA**.

For real login and live data you also need Supabase (and optionally EmailJS and the ESP32). Follow the step-by-step guide in [`docs/SETUP.md`](docs/SETUP.md).

> If the project files sit inside a sub-folder of this repository (for example `smart-ai-waste-segregation-system/`), run `cd smart-ai-waste-segregation-system` before step 2.

## Environment variables

Copy `.env.example` to `.env`. Never commit `.env`; it is already git-ignored.

| Variable | Purpose |
|---|---|
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase public (anon) key. Never use the `service_role` key here |
| `VITE_EMAILJS_SERVICE_ID`, `VITE_EMAILJS_TEMPLATE_ID`, `VITE_EMAILJS_PUBLIC_KEY` | EmailJS values for visitor login codes |
| `VITE_COLAB_URL` | URL of the Colab FastAPI / ngrok server for live AI sorting |
| `VITE_DEMO_MODE` | `true` to preview the dashboard with demo data |
| `VITE_CONTACT_EMAIL` | Optional contact email shown in the footer and About page |

Every `VITE_*` variable is visible in the browser, so only put public values in it.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Type-check and create the production build in `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run typecheck` | Run the TypeScript checks only |

## Deployment

The site is deployed on Netlify. For Netlify or Vercel:

1. Import this repository.
2. Build command: `npm run build`. Output directory: `dist`.
3. Add the environment variables from the table above.
4. Single-page-app routing is already configured (`public/_redirects` and `vercel.json`).

More detail is in [`docs/SETUP.md`](docs/SETUP.md#7-deploy).

## Team

Team **Zeroth Loop**, B.Tech CSE (IoT and Cyber Security incl. Block Chain Technology), Prestige Institute of Engineering, Management and Research, Indore.

| Member | Role |
|---|---|
| Shivam Raikwar | Hardware implementation |
| Ayush Tanwar | Idea and model training |
| Harshali Gour | Software and dashboard |
| Vaibhav Sharma | Research |
| Sadiqua Shaikh | Report and poster |

Under the supervision of Dr. Rajesh Kumar. Project coordinator: Dr. Pritika Bahad.

## Contributing

New contributors are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) for the workflow, branch and commit conventions, and the pull request checklist.
