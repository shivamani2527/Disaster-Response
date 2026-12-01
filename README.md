# Disaster-Response
This web app simulates the disaster management, when the disaster it is very difficult to get help. so the help might be the next person, it need not be the government
ReliefSync — Peer-to-Peer Hyperlocal Disaster SOS & Community Relief Mesh

Social Impact Software Project aligned with Feeding India by Zomato (Eternal Foundation)

Eliminating centralized emergency bottlenecks through unified, single-mode hyperlocal SOS broadcasting, live GPS rescue navigation, and OTP-verified relief handoffs.

📖 Overview

During urban floods, cyclones, or severe heatwaves, centralized disaster helplines and NGO dispatch desks quickly become overwhelmed. Stranded households often cannot reach distant relief camps, while neighbors, local volunteers, and Zomato/Feeding India riders within a 1–5 km radius already have spare food, drinking water, medical aid, or rescue capacity.

ReliefSync replaces the rigid "Provider vs. Beneficiary" split with a unified, single-mode community relief mesh:

Any citizen can tap "Ask for Help (Broadcast SOS)" to transmit a geo-tagged emergency beacon with household headcount, urgency tier, and auto-calculated Feeding India relief kit requirements.

Nearby users within an adjustable proximity ring (1 km, 3 km, 5 km, 10 km) receive instant visual/audio alerts, claim the request to prevent duplicate trips, lock the SOS person as a live GPS destination with turn-by-turn street routing, and verify physical delivery using a 4-digit Handoff OTP.

✨ Key Features

1. Unified Single-Mode Peer Interface

Ask for Help (SOS Beacon): Broadcasts exact GPS coordinates, reverse-geocoded street address, household size, and required items (Cooked Hot Meals, Drinking Water, Dry Ration Kit, Medical/Infant Aid).

Share Surplus Food / Supplies: Lets community kitchens, restaurants, or neighbors drop passive supply pins so nearby residents can locate available meals and water.

2. Expanding-Radius Geo-Alert Radar

Configurable proximity ring (1 km to 10 km) centered on the user's live GPS pin.

Computes real-time Haversine distance to every active beacon in Firebase and triggers an instant proximity alert + Web Audio chime when a new SOS arrives inside your radius.

3. Live Rescue Navigation & Destination Locking

Clicking "I Can Help (Lock Destination)" atomically assigns the request (HELPER_EN_ROUTE) to prevent duplicate crowding.

Renders a live street route and real-time distance/ETA countdown using Google Maps Directions API (with automatic fallback to OSRM + Leaflet/Esri Dark Canvas).

Includes a "Move Closer (Live GPS Sim)" control for instant end-to-end hackathon/portfolio demonstrations.

4. Dynamic Feeding India Relief Kit Sizing Engine

Automatically computes recommended supplies based on household headcount (Math.ceil(people / 4) Family Dry Ration Kits + people × 3L Clean Water + people Hot Meal Packs).

5. 4-Digit OTP Handoff Verification & Citizen Authentication

Authentication Gateway: Supports New Citizen Registration (with Full Name, Phone Number, Neighborhood, Email, and SHA-256 hashed password) and Sign In via either Email or Phone Number + 6-Digit OTP.

Proof-of-Delivery: Each SOS generates a unique 4-digit handoffOtp shared by the recipient upon arrival to close the beacon (FULFILLED).
