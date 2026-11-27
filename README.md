# FitForge: SweatSquad Showdown

A full-stack hackathon starter project based on the supplied problem brief.

## Features included
- Workout logger for Running, Cycling, Push-ups and Gym
- MET-based points engine: `Points = Duration × MET Factor × Intensity Multiplier`
- Input validation and 180-minute daily logging limit
- Five demo squads and 20 demo members
- Squad leaderboard, squad directory and member roster
- Weekly performance chart using Chart.js
- Achievement showcase and milestone evaluation on workout logging
- Weekly boss battle health bar
- Squad activity feed
- Create squad form
- JSON file persistence (no database installation required)

## Tech stack
- React + TypeScript + Vite
- Node.js + Express + TypeScript
- Chart.js / react-chartjs-2
- JSON data store

## Requirements
Node.js 18 or newer and npm.

## Run locally
1. Extract the ZIP.
2. Open a terminal in the extracted `fitforge-sweatsquad` folder.
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start frontend and backend:
   ```bash
   npm run dev
   ```
5. Open the local URL printed by Vite (normally http://localhost:5173).

The Express API runs on http://localhost:4000.

## Demo account
The UI uses the first seeded demo member, Alex Morgan, in Iron Legion. No login is required for this prototype.

## Points calculation
MET factors used in this prototype:
- Running: 9.8
- Cycling: 7.5
- Push-ups: 8.0
- Gym: 5.0

Intensity multipliers:
- Low: 0.8
- Moderate: 1.0
- High: 1.2

Example: 30 minutes running at High intensity = `30 × 9.8 × 1.2 = 352.8`, rounded to 353 points.

## API
- `GET /api/dashboard` — dashboard data
- `POST /api/workouts` — log a workout
- `POST /api/squads` — create a squad

## Notes / extension ideas
This is a hackathon prototype, not a production fitness tracker. Authentication, real-time WebSockets, push notifications, wearable imports and verified activity data are not connected. The supplied brief's demo mentions 320 points for a 30-minute run; the formula and sample MET values in this implementation calculate points from the selected MET factor and intensity. Adjust the factors if your judges require a particular scoring calibration.
