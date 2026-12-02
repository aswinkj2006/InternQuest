<p align="center">
  <img src="assets/readme/hero.svg" alt="InternQuest — Tactile 3D Undergraduate Internship Hub" width="100%" />
</p>

<p align="center">
  <strong>Tactile 3D internship discovery hub &amp; Kanban tracker for undergraduate students, backed by a daily Python scraper.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white" alt="Python 3" />
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/InternQuest" alt="Last Commit" />
</p>

---

## Overview

**InternQuest** is a zero-backend single-page application designed for 2nd-year (sophomore) and undergraduate students in India searching for technical internships. It pairs a tactile 3D neo-brutalist CSS interface with a scheduled GitHub Actions Python scraper (`scraper.py`) that refreshes `listings.json` daily and stores your personal application pipeline locally in `localStorage`.

## Screenshots / Preview

<!-- TODO: add screenshots of the Discover Hub and Kanban Tracker Board -->

```mermaid
graph TD
    A[GitHub Actions Daily Cron] -->|Runs| B[scraper.py]
    B -->|Scrapes Internshala| C[listings.json]
    C -->|Committed to Repo| D[Static Web App]
    D -->|Loads Listings| E[Discover Hub UI]
    E -->|Apply / Track| F[Browser localStorage]
    F -->|Hides Tracked Roles| E
```

## Features

- **Tactile 3D CSS UI**: Custom 3D-shadowed cards, buttons, and panels built in pure CSS (`style.css`) with zero UI framework overhead.
- **India & Remote Internship Focus**: Categorizes roles into Software, AI/ML/Data, Product, and Hardware, with Rupee (`₹`) stipends, duration, and WFH/city filters.
- **Sophomore-Friendly Filter**: Built-in toggle (`isSophomoreFilterActive`) to surface undergraduate and 2nd-year-friendly opportunities.
- **Kanban Application Tracker**: Drag-and-drop board across **Applied**, **Interviewing**, **Offers**, and **Rejected**, persisted in `localStorage`.
- **Auto-Tracking & Confetti**: Clicking **Apply Now** prompts to track the role automatically; moving an application to **Offers** triggers an HTML5 canvas confetti celebration.
- **Automated Daily Catalog**: `.github/workflows/scrape.yml` runs `scraper.py` via BeautifulSoup4 + Requests to update `listings.json` (with an offline fallback seed list in `app.js`).

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, Vanilla JavaScript (`app.js`), Vanilla CSS3 (`style.css`) |
| Scraper | Python 3, `requests`, `beautifulsoup4` (`scraper.py`) |
| Automation | GitHub Actions (`.github/workflows/scrape.yml`) |
| Persistence | Browser `localStorage` + static `listings.json` |

## Getting Started

### Prerequisites

- Python 3.9+ (for local server and optional manual scraping)
- `requests` and `beautifulsoup4` (only needed to run `scraper.py` locally)

### Run the Web App Locally

```bash
git clone https://github.com/aswinkj2006/InternQuest.git
cd InternQuest
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser.

### Run the Scraper Manually (Optional)

```bash
pip install requests beautifulsoup4
python3 scraper.py
```

## Project Structure

```text
├── .github/workflows/
│   └── scrape.yml       # Scheduled daily GitHub Actions scraper job
├── assets/readme/       # README visual assets
├── app.js               # State management, filtering, Kanban drag-and-drop
├── index.html           # Single-page app entry point
├── listings.json        # Auto-updated internship catalog
├── scraper.py           # Internshala scraper outputting listings.json
└── style.css            # Tactile 3D UI styles and status tokens
```

## Contributing

Issues and pull requests are welcome. If deploying your own fork to GitHub Pages, enable **Read and write permissions** under **Settings → Actions → General → Workflow permissions** so the daily scraper can commit `listings.json`.

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006)
