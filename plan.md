# SOLARSURE LK implementation plan

## Product scope
SOLARSURE LK is a Sri Lankan solar marketplace and aftercare platform with public discovery tools, customer quote and SolarCare journeys, business lead management entry points, and admin-ready operational surfaces. English, Sinhala, and Tamil are first-class UI languages with locale-prefixed URLs and persisted selection.

## Implementation approach
- React + Wouter frontend served by the managed Vite/Express starter.
- Drizzle/MySQL schema for users, businesses, quote requests, solar systems, daily updates, and newsletter subscriptions; tRPC procedures provide validated read/write APIs.
- Manus OAuth remains the secure account provider; protected procedures gate customer dashboard mutations and admin surfaces.
- Public pages use curated, clearly labelled content and do not fabricate official tariffs, company credentials, reviews, or live prices. Official information is shown as a source-aware update feed with last-checked status.
- A small design system in CSS uses the brand navy, solar gold, and energy green with warm white surfaces, rounded cards, editorial headings, and responsive layouts.
- The initial build prioritizes end-to-end customer value: company discovery, estimate calculator, quote request capture, multilingual navigation, and dashboard entry. Business/admin sections are represented with real routes and API-ready data structures; payment/provider credentials remain configuration-dependent.

## Project structure
- `client/src/App.tsx`: locale-aware router and shared shell.
- `client/src/pages/Home.tsx`: public homepage, finder, calculator, quote form, updates, knowledge hub, business CTA, and dashboard surfaces.
- `client/src/index.css`: visual system, responsive layout, typography, and component primitives.
- `server/routers.ts`: public and protected tRPC procedures for companies, quote requests, systems, updates, and newsletter subscriptions.
- `server/db.ts`: database access helpers.
- `drizzle/schema.ts`: relational tables and enums for the first usable release.
- `public/manus-routes.json`: route manifest for the managed web runtime.

## Design direction
Three candidate directions: (1) Nordic utility editorial, probability 0.04; (2) coastal solar-tech hospitality, probability 0.07; (3) dark enterprise control room, probability 0.03. Chosen: coastal solar-tech hospitality.

### Design Movement
A premium Sri Lankan renewable-energy editorial system: crisp utility UI layered over warm daylight photography, with navy panels and small gold signal accents.

### Core Principles
Trust before hype; progress over decoration; local clarity; calm density for complex information.

### Color Philosophy
Deep navy anchors trust and technical seriousness; solar gold marks energy and action; energy green signals verified, sustainable progress; warm white keeps long forms approachable.

### Layout Paradigm
Asymmetric editorial bands and split hero panels lead into compact operational cards; content alternates between wide narrative rails and focused side panels instead of a repetitive centered grid.

### Signature Elements
A thin gold “energy line” under section titles; location-aware district chips; verification and source-status pills with explicit labels.

### Interaction Philosophy
Every button either advances a task, opens a real route, or saves a real record. Forms give immediate estimates and clear consent language; unsupported live integrations are labelled rather than simulated.

### Animation
Use subtle 160–220ms fades and slide-ups for cards, hover lift for actionable surfaces, and no looping motion that competes with forms or data.

### Typography System
Use a humanist sans stack for Sinhala/Tamil legibility with a restrained serif display stack for editorial headings. Strong 12–13px labels, 16px body, 44–64px hero display on desktop.

### Brand Essence
The trusted decision layer between Sri Lankan households and solar providers; clear, local, accountable. Personality: assured, practical, optimistic.

### Brand Voice
Headlines are direct and outcome-led. CTA copy sounds like a useful next step: “See your solar range” and “Compare with confidence.”

### Wordmark & Logo
SOLARSURE LK wordmark with a small rising sun arc and a single diagonal energy beam replacing the “I” stem.

### Signature Brand Color
Solar gold `#F0B429`, used sparingly as the recognizable action signal.
