# Spain Consulate Appointment Checker

> **ARCHIVED - NO LONGER MAINTAINED**
>
> As of 2026, the application window for Spanish citizenship under the **"Law of Grandchildren" (Ley de Nietos / Ley de Memoria Democrática)** has officially closed. This repository is no longer maintained or monitored, and the script will no longer function as intended.
>
> This project served its purpose and helped during the application period. It remains public for historical and educational purposes.

---

## What was this?

This was an automated tool built to solve a very specific problem: **getting an appointment at the Spanish Consulate in Santiago, Chile was nearly impossible.**

### The Background

Spain's **Democratic Memory Law** (Ley de Memoria Democrática), commonly known as the "Law of Grandchildren" (Ley de Nietos), allowed descendants of Spanish citizens who fled or were exiled during the Spanish Civil War and Franco's dictatorship to claim Spanish citizenship. This was a historic opportunity for many families across Latin America to reconnect with their roots.

However, the demand was overwhelming. Consulates were flooded with applications, and appointment slots would appear and disappear within seconds. Manually refreshing the page was a losing battle.

### The Solution

This script automated the process:
1. Used **Puppeteer** (headless browser automation) to navigate the Spanish consulate's appointment system
2. Checked if "LEY MEMORIA" appointment slots were available
3. Sent **instant push notifications** to your phone via Pushover when slots opened up

It ran on a schedule (via cron job or render.com), checking continuously so you didn't have to.

---

## Technical Details (for reference)

### Environment

- Linux/MacOS
- Node.js 20

### Installation

```bash
npm install
```

### Running the Script

The script runs once per execution. Use a scheduler (cron, render.com cron jobs, etc.) to run it periodically.

```bash
node index.js
```

For production mode:
```bash
NODE_ENV=production node index.js
```

### Push Notifications (Pushover)

The script used [Pushover](https://pushover.net/) for notifications—a one-time $4.99 payment for 10k push notifications per month.

Required environment variables:
```
PUSHOVER_APP_TOKEN=<App key>
PUSHOVER_USER_KEY=<User or Group key>
```

### Deployment on Render

This was deployed on render.com. Due to Puppeteer cache issues, a workaround was needed:

- Set `PUPPETEER_CACHE_DIR=/opt/render/project/puppeteer`
- Use the `render-build` and `render-run` commands
- See `puppeteer.config.cjs` for the cache workaround

---

## License

This project was built quickly for personal use during the application window. It was never intended to be a scalable or maintainable solution—just a tool that got the job done when it mattered.
