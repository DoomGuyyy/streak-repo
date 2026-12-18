# 🔥 Streak

A habit, focus and wellness tracker with a **Liquid Glass** inspired interface. It is a single HTML file with no build step and no dependencies. Your data stays in your browser.

> <h3 align="center">✨ <i>Interface & Dashboard Overview</i> ✨</h3>

<p align="center">
  <img src="schreenshot.png" alt="Streak App UI Overview" width="100%">
</p>

</p>

>
> <!-- ![Streak screenshot](docs/screenshot.png) -->

## Features

| Area | What it does |
| --- | --- |
| **Home** | Daily progress ring, best streak, level and XP, badges, quick focus buttons, a daily thought |
| **Habits** | Add and check off habits, per-habit streaks |
| **Focus mode** | Study, Gym, Deep work and Meditate presets, adjustable timer, break and rest timers, set counter, optional brown noise, session log |
| **Wellness** | Water tracker, mood log, sleep tracker with a 7-day chart |
| **Nutrition** | Calorie and macro tracking, personalised daily targets, meal templates, weekly summary, weight log with trend and BMI |
| **Workouts** | Lift logger with personal records, plus a smart weekly plan generator based on goal, level, place and body weight |
| **Goals** | Custom goals with targets and progress bars |
| **Sober space** | Live clean-time counters, milestones, money saved, urge toolkit with a breathing guide, support circle of trusted contacts |
| **Journal** | Mood-tagged diary entries |
| **Insights** | 18-week heatmap, weekly chart, focus time by mode, backup export and import |
| **Widgets** | Ten live Liquid Glass tiles: activity rings, calendar, goal tracker, gauges, heart rate, music player, notes, focus time, clock, wellness |
| **Themes** | Nine aurora colour themes, dark and light mode, four icon styles, glass icon set |
| **Welcome screen** | Animated Liquid Glass intro with a live progress ring |

Aurora themes, dark and light mode and icon styles are chosen on the **Themes** page.

## Run it

No install needed.

```bash
git clone https://github.com/<your-username>/streak.git
cd streak
python3 -m http.server 8000   # or just open index.html
```

Then visit `http://localhost:8000`.

## Deploy free with GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Push to `main`. The included workflow (`.github/workflows/pages.yml`) publishes the site.

## Install on your phone

**Option 1: install as an app (easiest).** After deploying to GitHub Pages, open the site in Chrome on Android, tap the menu, then **Install app** (or **Add to Home Screen**). On iPhone, open it in Safari, tap Share, then **Add to Home Screen**. It runs full screen and works offline.

**Option 2: build an APK.** The repo includes a workflow that wraps the app with [Capacitor](https://capacitorjs.com) and builds a debug APK in the cloud:

1. Push the repo to GitHub.
2. Open the **Actions** tab, choose **Build Android APK**, and click **Run workflow**.
3. When it finishes, download the `streak-apk` artifact, unzip it, and copy `app-debug.apk` to your phone.
4. Open it and allow **Install unknown apps** when Android asks.

This is an unsigned debug build for personal use. To publish on Google Play you would create a signed release build.

## About the AI features

The wellness coach, photo and text meal estimates, and AI reviews were built for Claude's artifact environment, which provides the AI access. When you run the app on your own host, those buttons show a friendly "not available here" message, and everything else works normally.

To make them work for everyone you would add a small backend that holds an API key and proxies requests. That is on the roadmap below.

## Data and privacy

All data is stored in your browser's `localStorage`. Nothing is sent to a server. Use **Insights → Export backup** to save a JSON copy and **Import** to restore it on another device.

## Health disclaimer

Streak is a personal tracking tool, not medical care. Calorie and workout suggestions are estimates and can be wrong. Please consult a doctor or registered dietitian before changing your diet or exercise routine, especially with a health condition, pregnancy, or a history of disordered eating. Stopping alcohol suddenly after heavy use can be medically dangerous, so speak to a doctor first. If you are in immediate danger, contact your local emergency number.

## Roadmap

- [ ] Backend and accounts so data syncs across devices
- [ ] API proxy so the AI coach and photo scan work on any host
- [x] Installable PWA and APK build
- [ ] Reminders
- [ ] Weekly challenges and more badges
- [ ] Custom focus presets

## Tech

Plain HTML, CSS and JavaScript. No frameworks, no build tools.

## License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information
