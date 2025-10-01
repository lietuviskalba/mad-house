# Mad House Project

## Overview
Mad House is a web app hosted at lingaitis.com/madhouse, serving as a collection of small-scale web apps for fun or practice purposes. It's built with React (frontend) and Node.js (backend if needed), with potential future integration of PostgreSQL for databases. For now, data persistence (e.g., high scores) can use JSON files or browser local storage.

The first sub-app is a "Numbers Practice Game":
- Generates two random integers (start with addition).
- User inputs the sum.
- If correct, input turns green; if wrong, turns red and shows correct answer.
- Clicking to proceed starts a new round.
- Future expansions: Subtraction/multiplication/division, timers, streaks, score tracking.

## Tech Stack
- **Frontend**: React (for interactive UI components and routing).
- **Backend**: Node.js with Express (for APIs, if needed for data handling).
- **Database**: JSON files initially; PostgreSQL later for persistent storage.
- **Tools**: VS Code (IDE), GitHub (version control), Git (terminal commits).
- **Deployment**: To be hosted on a Linux server (existing old PC setup).

## Folder Structure
- `client/`: React frontend (UI, game logic).
- `server/`: Node.js backend (API, data).

## Setup Instructions
1. Clone the repo: `git clone https://github.com/yourusername/mad-house.git`
2. Install frontend deps: `cd client && npm install`
3. Install backend deps: `cd ../server && npm install`
4. Run frontend: `cd client && npm start`
5. Run backend: `cd server && node index.js` (add later).

## Roadmap
- Phase 1: Basic numbers game (addition only, client-side).
- Phase 2: Add operations, timer, streaks.
- Phase 3: Backend for score saving (JSON -> PostgreSQL).
- Phase 4: Deploy to lingaitis.com/madhouse.

## Development Notes
- Develop on Fedora laptop.
- Commit via terminal: `git add . && git commit -m "Message" && git push`