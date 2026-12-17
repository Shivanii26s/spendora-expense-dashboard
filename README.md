# Spendora — Personal Expense Dashboard

A responsive expense tracker built for Program 05 (AI Assisted Software Development Lab).

## Run locally
Open `index.html` in a modern browser. No installation, server, API key, or build step is required.

## Deploy publicly (Netlify Drop)
1. Extract `Spendora-Project.zip` on your computer.
2. Open https://app.netlify.com/drop in your browser.
3. Drag the extracted **Spendora** folder onto the drop area.
4. Wait for deployment. Netlify will provide a public `https://....netlify.app` URL.
5. Open that URL in a private/incognito window to verify it works, then submit that URL to Google Classroom.

Do not submit a `file://` or `localhost` address; those only work on your computer.

## Features
- Expense form with amount > 0 validation, required category, date defaulting to today, and 120-character note limit.
- Transaction list sorted newest-first, with category tags and delete confirmation.
- Six seeded categories plus add/edit/recolour/delete category management. Categories in use cannot be deleted.
- localStorage persistence across browser reloads on the same browser/device.
- Current-month spending summary, top category, six-month trend chart and category donut chart.
- CSV export with id, amount, category, date and note columns.
- Responsive layout for desktop and mobile.

## Data note
Data is stored in the browser's localStorage. The teacher can open the public site, but your locally entered transactions do not automatically appear on another computer. For a demo, add sample transactions after opening the deployed site on the presentation computer.
