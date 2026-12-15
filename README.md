# VOYENTRA frontend (preview)

A responsive React + Vite frontend for the VOYENTRA travel ecosystem, with TRIPY as the central travel assistant.

## Included screens and feature areas

- Home dashboard and destination inspiration
- User profile and personalization
- Trip creation and trip collection
- Itinerary activity management (add activities)
- Travel discovery and destination filters
- Flight, train and bus search interface
- Accommodation search and stay cards
- Places, restaurants and local discovery
- Map and route-planning preview
- Weather dashboard and forecast preview
- TRIPY conversational assistant preview
- Budget overview, editable budget and expense tracking
- Language translation interface
- Currency conversion estimate interface
- Safety and emergency information hub
- Travel document organizer interface
- Notifications center
- Settings and privacy preference toggles

## Run locally

Requires Node.js 18+.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To create a production build:

```bash
npm run build
```

## Important implementation notes

This is a frontend starter/preview. It includes interactive navigation, forms, local demo state and localStorage persistence for trips, itinerary activities and expenses. It does **not** include a backend, real authentication, database, live travel provider integrations, live maps/navigation, live weather, live exchange rates, production AI orchestration, notifications delivery, secure document storage, or payment/booking processing.

The project overview specifies external booking links for the MVP and no native booking/payment processing. Keep that confirmation gate when integrating providers: recommendations and selections are not bookings, and a booking must not be marked confirmed without provider confirmation.

Before production, connect secure backend services and authorized APIs, implement server-side authorization and user data isolation, add validation/error handling/monitoring/audit logging, and test accessibility, responsiveness and security. Do not put provider secrets in frontend code.
