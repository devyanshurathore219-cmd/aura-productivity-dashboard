# Aura — Productivity Dashboard

A glassmorphic personal productivity dashboard combining a todo list, hourly daily planner, habit goals, Pomodoro focus timer, live weather widget, real-time clock, and theme switcher.

**Live Demo:** [sheryains-project-9.vercel.app](https://sheryains-project-9.vercel.app)

## Features

- **Todo List:** Organize tasks by priority and track remaining items.
- **Hourly Daily Planner:** Time-block your day with hourly slots.
- **Daily Goals:** Habit tracking with visual progress bar feedback.
- **Focus Tools & Widgets:** Pomodoro focus timer, live weather indicator, real-time date/clock, daily motivation, and dark/light glassmorphic themes.
- **Optional Express API Scaffold:** Includes a `server.js` backend entry point defining Express, JWT, and bcrypt-based admin/config/quote routes (requires a `./db` module and an environment-configured `JWT_SECRET` for self-hosted backend use).

## Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript (ES6+), Google Fonts (*Outfit*), Lucide Icons
- **Server Scaffold:** Node.js, Express, `jsonwebtoken`, `bcryptjs`
- **Deployment:** Vercel (static frontend)

## Getting Started (Static Frontend)

```bash
git clone https://github.com/devyanshurathore219-cmd/aura-productivity-dashboard.git
cd aura-productivity-dashboard
npx serve .
```

> **Note for backend/self-hosting:** Before running `server.js` in production, provide the missing `./db` storage module and move the JWT signing key into an environment variable (e.g., `process.env.JWT_SECRET`).

## Author

**Devyanshu Rathore** — [GitHub](https://github.com/devyanshurathore219-cmd) · [LinkedIn](https://www.linkedin.com/in/devyanshu-rathore-a578303b2)
