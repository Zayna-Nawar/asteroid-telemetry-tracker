# Asteroid Telemetry Tracker

A production-grade web dashboard monitoring Near-Earth Object close-approach telemetry data in real time, built following strict Agile/Jira workflows.

## 🚀 Live Demo
- [View Live on GitHub Pages](https://your-username.github.io/asteroid-telemetry-tracker/)

## 🛠️ Features & Technical Implementation
- **Live NASA JPL NeoWs API Integration**: Fetches real-time asteroid close-approach telemetry data dynamically (`DEMO_KEY`).
- **Agile Jira Workflow**: Developed using branch-per-ticket tracking (`SCRUM-11` through `SCRUM-15`).
- **Upcoming vs. Past Approaches**: Automatically categorizes asteroids using epoch timestamps.
- **Dynamic Sorting**: Instantly re-orders telemetry cards by Closest Date or Closest Miss Distance.
- **Responsive Mobile UI**: Fully optimized grid layout and typography for mobile, tablet, and desktop viewports.
- **Error Handling & Status Display**: User-friendly fallback messaging and live data source timestamps.

## 🧪 Testing & Reflection
- **Testing**: Verified across mobile and desktop viewports using VS Code Live Server and Chrome DevTools. Handled API rate-limiting edge cases with user-friendly error notifications.
- **Reflection**: Migrating from static local JSON to a live external REST API required careful handling of nested object structures and asynchronous JavaScript (`async/await`), ensuring robust error boundaries and smooth UI performance.