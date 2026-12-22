# Cricket Auction LIVE

A real-time cricket player auction dashboard for managing five teams, player sales, squads and team budgets.

[Live website](https://cricket-auction-demo.onrender.com/) · [Source code](https://github.com/1jt23cs138-bit/cricket-auction-portfolio)

## Features
- Live updates across connected browsers using Socket.IO.
- Player bidding, sold/unsold status, squad management and budget tracking.
- Sale corrections, undo, and CSV results export.
- Read-only public demo with 50 fictional players and five teams, including 15 sample sales and 3 unsold players. All prices are auction points, not money.
- Server-side authorization for administrative events in private mode.

## Technology
HTML, CSS, JavaScript, Node.js, Express, Socket.IO and JSON file storage. Hosted on Render.

## Run locally
Install Node.js 20 or later, then run:
```sh
git clone https://github.com/1jt23cs138-bit/cricket-auction-portfolio.git
cd cricket-auction-portfolio
npm install
npm start
```
Open http://localhost:3000. The default demo is read-only and does not persist changes.

## Private operation
Set DEMO_MODE=false, ADMIN_PIN to a strong unique password (at least 16 characters), and AUCTION_DATA_FILE to an absolute path outside the repository containing a backed-up version-2 auction JSON file. Use HTTPS and restrict access to the private deployment: viewer access to auction results is otherwise public. Never commit real player data or credentials. Use persistent storage for the private data file. The public portfolio demo is deployed separately from the original tournament service.

## Screenshots

![Cricket Auction dashboard showing sample sales, team budgets and squads](Screenshot%202026-12-22%20163156.png)

*Portfolio demo with fictional players and point-based auction results.*

## Privacy
This portfolio repository contains fictional auction data only. The public demo is read-only.
