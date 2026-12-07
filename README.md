# Studyspace — 15-Day Interview Prep Planner

A lightweight, browser-based planner for organizing interview preparation into a 15-day study schedule. Track question sets across six technical and interview subjects, monitor overall and per-subject progress, and pick up where you left off.

## Table of Contents

- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Project Architecture](#project-architecture)
- [Folder Structure](#folder-structure)
- [Installation and Setup](#installation-and-setup)
- [How to Run the Project](#how-to-run-the-project)
- [Usage Instructions](#usage-instructions)
- [Screenshots](#screenshots)
- [API Documentation](#api-documentation)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)
- [Author / Developer](#author--developer)

## Problem Statement

Interview preparation can involve many topics and hundreds of questions. Without a clear plan and visible progress, it can be difficult to decide what to study next or see how much work remains. This project provides a simple daily checklist and progress dashboard to make a defined preparation plan easier to follow.

## Objectives

- Divide a fixed set of interview questions into a balanced, 15-day schedule.
- Make it easy to check off daily subject tasks and return to the next unfinished day.
- Show completed questions, remaining questions, completed days, and subject-level progress.
- Keep saved progress available in the user's browser without requiring an account or server.

## Key Features

- A 15-day study plan covering **466 questions** across six subjects:
  - OOPs Fundamentals — 40 questions
  - Top 100 Python Questions — 100 questions
  - Advanced Python Questions — 40 questions
  - Operating Systems — 106 questions
  - DBMS + SQL — 140 questions
  - HR Questions — 40 questions
- Daily checkboxes show the question range assigned to each subject.
- Dashboard with overall completion percentage, completed and remaining question counts, completed days, and progress by subject.
- Filters for all, pending, and completed days.
- “Continue studying” navigation to the first day with unfinished tasks.
- Confirmation before resetting progress, plus a completion message when all 466 questions are complete.
- Progress is saved in browser `localStorage`; storage problems are surfaced in the interface.
- Responsive layout and accessible labels/status information for interactive controls and progress indicators.
- Existing version-1, 20-day saved progress is migrated when the app loads.
- A suggested morning, afternoon, evening, and revision routine.

## Technology Stack

| Technology | Use |
| --- | --- |
| HTML5 | Page structure and accessible interface markup |
| CSS3 | Layout, visual styling, responsive breakpoints, and reduced-motion handling |
| JavaScript (vanilla) | Schedule generation, interactions, progress calculations, and persistence |
| Browser `localStorage` | Saving planner progress locally in the current browser |

[![HTML5](https://img.shields.io/badge/HTML5-markup-orange)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-styles-blue)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow)](https://developer.mozilla.org/docs/Web/JavaScript)

The project has no application framework, package manager, database, or server-side component. The stylesheet requests DM Sans and Manrope from Google Fonts and includes system-font fallbacks.

## Project Architecture

This is a static, client-side application:

1. `index.html` provides the page sections and the elements that JavaScript updates.
2. `style.css` defines the visual design, responsive layout, and interactive states.
3. `script.js` defines the six subjects and their question totals, builds and validates the 15-day schedule, renders the day and subject cards, and updates dashboard statistics.
4. The browser's `localStorage` stores completed day/subject tasks. On startup, the app restores supported saved data and migrates older version-1 progress when possible.

The schedule dates currently defined by the app are **October 23 through November 6, 2026**.

There are no API calls or external application services. Google Fonts is the only external resource referenced by the project.

## Folder Structure

```text
Tracker/
├── index.html    # App markup and page content
├── script.js     # Schedule, progress, persistence, and UI interactions
├── style.css     # Styling and responsive layout
└── README.md     # Project documentation
```

## Installation and Setup

No dependency installation or build step is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/himatentu/Tracker.git
   cd Tracker
   ```

2. Use a modern web browser. For local development, use Python 3's built-in static file server as described below.

## How to Run the Project

From the project directory, start a local server:

```bash
py -m http.server 8000
```

If the `py` launcher is unavailable, use:

```bash
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser. Stop the server with `Ctrl+C`.

The app is static and can also be hosted by any static web server. A local server is recommended so browser storage behaves consistently for the site origin.

## Usage Instructions

1. Open the planner and review the overall dashboard and progress by subject.
2. In a day card, check a subject when you have completed that day's assigned question range.
3. Use **All days**, **Pending**, or **Completed** to filter the schedule.
4. Select **Continue studying** to jump to the earliest day with an unfinished subject task.
5. Your progress is saved in the current browser's local storage and restored when you return to the same site in that browser.
6. Select **Reset progress** and confirm to clear this planner's saved progress from the current browser.

Progress is local to the browser and site origin; it is not synchronized between devices. Clearing browser data or using a different browser/profile may remove or hide saved progress.

## Screenshots

No screenshot files are present in the repository.

## API Documentation

Not applicable. The project does not define or consume an application API.

## Future Enhancements

No future enhancements or roadmap are documented in the repository. The features described above are the implemented scope.

## Contributing

Contributions can be proposed through GitHub issues or pull requests:

1. Fork the repository and create a branch for your change.
2. Keep changes focused and consistent with the existing static HTML, CSS, and JavaScript structure.
3. Test the app in a browser, including progress saving and the relevant responsive layout.
4. Open a pull request describing the change and how it was verified.

There is no automated test or build command configured in the repository.

## License

No license is specified in the repository.

## Author / Developer

Author or developer attribution is not specified in the repository.
