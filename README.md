# StudyMate – Your Smart Student Companion

A responsive, client-side student productivity app built with HTML5, CSS3 and vanilla JavaScript. Data is stored in the browser using `localStorage`; Chart.js powers the analytics charts.

## Run locally

**Option 1 – easiest:** open `index.html` in a modern browser. The app does not need a backend or build step.

**Option 2 – local development server:** from this folder run:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Features

- Dashboard with live assignment, task and study-session summaries.
- Assignment create, view, edit, delete, completion, search, filters and deadline sorting.
- Daily study planner with date selection, session completion tracking, and separate hour/minute duration inputs.
- Clickable dashboard statistic cards that open the matching section and apply relevant pending/completed filters.
- To-do task management with all / pending / completed filters.
- Automatic in-app deadline alerts for overdue, today, tomorrow and within-three-day deadlines.
- Progress tracker with a Monday–Sunday study-hours chart and assignment/task completion charts.
- Student profile, light/dark theme and clear-data controls.
- Responsive sidebar and layouts for desktop, tablet and mobile.

## Data and privacy

The app saves profile, assignments, study sessions, tasks, activity and theme in `localStorage` under the key `studymate.v1`. Data stays in the current browser and is not synchronised to other devices. Clearing browser site data will also remove it. No account, backend, paid API or external AI API is used.

Chart.js and the optional Google Font are loaded from public CDNs, so charts and the chosen font require an internet connection. Core data management and navigation run locally.

## Production build

There is no compilation step. The production files are `index.html`, `styles.css`, `app.js` and this README. Upload these files together to any static host.

## Deploy to GitHub Pages

1. Create a public GitHub repository, for example `studymate`.
2. Upload `index.html`, `styles.css`, `app.js` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for the Pages deployment to finish. Open the published URL shown in the Pages settings.

The app uses relative asset paths, so it works from a GitHub Pages project URL. No router rewrite or environment variables are required.

## Notes

- Deadline alerts are in-app only; no email, SMS or push notifications are sent.
- Study hours represent the durations of sessions the student adds. They are not measured automatically.
- Weekly chart values are calculated from the actual dates of saved sessions in the current Monday–Sunday week.
