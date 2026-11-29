# Build Daily Notes with AI

Build a small web app by asking AI for one change at a time and trying each
result yourself. Daily Notes lets you write and save notes, see them with
their dates and delete them. No coding experience is needed.

## Start the course

1. Open [`index.html`](index.html) in your browser.
2. Create a separate folder named `daily-notes` for the app. If you’ve already
   started, use your existing Daily Notes folder.
3. Follow the slides to open **GitHub Copilot in Visual Studio Code** or another
   local coding agent. Your agent needs to be able to edit the project folder
   and run commands on your computer. The slides show you how to check that
   Python 3 and Git are available before you start building.

Keep the course tab and your AI chat open side by side. After each change,
try it in the browser and use the **Report a result or get help** menu if you
need a starting message. The slideshow stores your progress in your browser
when storage is available. Use the same browser and the same copy of the
course to resume.

The app runs on your own computer. You’ll save versions locally with Git.
GitHub is optional, and the course shows both paths. Check what your workplace
allows before installing tools or using an online account on a work computer.

## Tech stack (the student's project)

| Layer | Technology |
|---|---|
| Backend | Python 3.x + Flask |
| Frontend | HTML, CSS and plain JavaScript with `fetch()` |
| Database | SQLite |
| Tests | pytest |
| Version control | Git locally, with GitHub as an option |

## Project structure (this course)

```
<project root directory>/
├── .github/
│   └── skills/
│       └── ai-kisalli-course-authoring/
│           └── SKILL.md  ← Course-editing rules for AI assistants
├── index.html          ← The interactive course slideshow
└── README.md           ← This file
```

When editing the course, use the guidance in
[the course-authoring skill](.github/skills/ai-kisalli-course-authoring/SKILL.md).
