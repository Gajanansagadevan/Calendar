# 📅 Calendarr — Smart Scheduling Website

A clean, dark-themed calendar web application built with pure HTML, CSS, and JavaScript. No frameworks or dependencies required — just open and go. https://gajanansagadevan.github.io/Calendar/

---

## 🚀 Live Preview

Simply open `CalendarApp.html` in any modern web browser to run the app instantly.

---

## ✨ Features

- **Month View** — Full monthly grid with color-coded event pills and day selection
- **Week View** — 7-column week layout showing events for the current week
- **Day View** — Hourly timeline (8 AM – 7 PM) for detailed daily scheduling
- **Event Sidebar** — Click any day in Month view to see its events and details
- **Navigation** — Previous / Next controls and a Today button for quick access
- **Color-coded Events** — Four categories: Meeting, Review, Personal, Deadline
- **Responsive Design** — Works on desktop, tablet, and mobile screens
- **Glassmorphism Navbar** — Sticky top bar with blur backdrop effect
- **Subtle Background Effects** — Grid lines and radial glow orbs for atmosphere

---

## 📁 Project Structure

```
calendarr/
├── CalendarApp.html   # Main website file (all-in-one HTML, CSS, JS)
└── README.md          # Project documentation
```

---

## 🛠️ Getting Started

### Option 1 — Open Locally
1. Download `CalendarApp.html`
2. Double-click the file to open it in your browser

### Option 2 — Host on GitHub Pages
1. Create a new GitHub repository
2. Upload `CalendarApp.html` and rename it to `index.html`
3. Go to **Settings → Pages → Deploy from branch**
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`

### Option 3 — Deploy on Netlify
1. Go to [netlify.com](https://netlify.com) and sign in
2. Drag and drop `CalendarApp.html` onto the Netlify dashboard
3. Your site is instantly published with a public URL

---

## 🎨 Color Palette

| Name    | Hex       | Used For              |
|---------|-----------|-----------------------|
| Accent  | `#6EE7B7` | Today highlight, active states |
| Indigo  | `#818CF8` | Review events         |
| Rose    | `#FCA5A5` | Personal events       |
| Amber   | `#FCD34D` | Deadline events       |
| Surface | `#0F1117` | Navbar & sidebar bg   |
| Card    | `#1A1F2E` | Calendar day cells    |

---

## 📅 Sample Events

The app comes pre-loaded with sample events for the current month:

| Day | Event            | Category |
|-----|------------------|----------|
| 3   | Team Standup     | Meeting  |
| 7   | Design Review    | Review   |
| 7   | Lunch w/ Client  | Personal |
| 12  | Release v2.0     | Deadline |
| 15  | Sprint Planning  | Meeting  |
| 19  | Code Review      | Review   |
| 23  | Product Demo     | Personal |
| 28  | Monthly Retro    | Deadline |

> To add your own events, edit the `sampleEvents` object in the `<script>` section of `CalendarApp.html`.

---

## 🌐 Browser Support

| Browser | Supported |
|---------|-----------|
| Chrome  | ✅ |
| Firefox | ✅ |
| Safari  | ✅ |
| Edge    | ✅ |

---

## 📄 License

This project is open source and free to use for personal and commercial projects.

---

> Built with ❤️ using pure HTML, CSS & JavaScript — no build tools, no dependencies.
