# 🎓 AI self-learning course — Learn to Code with AI

An interactive course that teaches beginners how to build real software by directing an AI — step by step, with professional habits from day one.

## What is this?

This project contains a guided course delivered as an interactive slideshow (`index.html`). The student works through the slides in the browser while chatting with an AI assistant. The AI acts as the teacher: it explains, implements, and reviews — but the student makes the decisions.

You do not have to complete the course in one session. The slideshow remembers
your current slide and checked items in your browser, so you can close it and
continue from where you left off later.

## What the student builds

A small personal notes web app called **"Daily Notes"**:
- Write a note
- See all notes
- Delete a note
- Simple, clean look

## How to start the course

Open `index.html` in your browser. That's it.

## What the student learns

- How to direct an AI to build software
- How to build one feature at a time
- How to save work safely with Git + GitHub
- How professional software projects are organized and good AI practices used

## Tech stack (the student's project)

| Layer | Technology |
|---|---|
| Backend | Python 3.x + Flask |
| Frontend | HTML + CSS + Vanilla JS |
| Database | SQLite |
| Tests | pytest |
| Version control | Git + GitHub |

## Project structure (this course)

```
<project root directory>/
├── .github/
│   └── skills/
│       └── ai-kisalli-course-authoring/
│           └── SKILL.md  ← Course-editing rules for AI assistants
├── index.html          ← The interactive course slideshow
├── README.md           ← This file
└── assets/
    └── architecture.png  ← Diagram (to be added)
```

AI assistants use the course-authoring skill automatically when editing or reviewing
`index.html`.
