---
name: ai-kisalli-course-authoring
description: Use automatically whenever editing, reviewing, or validating index.html or other AI self-learning course material. Preserve the beginner-first teaching flow, English slide copy, copy-ready AI prompts, course decisions, and the locked Daily Notes project stack.
---

# AI self-learning course Authoring

Use this skill for every change to `index.html` and for course-authoring work that affects its slides or prompts.

## Know the workspace

- This repository contains the AI self-learning course and its self-contained slideshow. The author is maintaining or reviewing the course, not completing the student exercises.
- `index.html` is the source of the course slides.
- Daily Notes is the example application that a student builds in a separate project. Do not create or expect its Flask application, `progress.md`, `decisions.md`, or project skill in this course repository.
- References to those student files inside slides and copy-ready prompts are intentional. They describe the separate student project.

## Preserve the course design

- Keep all slide content, prompts, and course UI text in English.
- Present the AI as the interactive teacher, implementer, and guide. The student directs the work and makes choices; the AI writes the code and handles GitHub commands.
- Use the slideshow as a parallel navigation tool alongside chat. Cover one phase at a time and do not give instructions before their slide.
- Keep the Git workflow as simple as possible: the student creates a GitHub repository, shares its URL, and the AI handles the commands.
- Remind students about possible workplace GitHub restrictions early in the course.

## Write for a complete beginner

- Use plain, natural language. Avoid technical terms, or explain them immediately with familiar words.
- Keep explanations short and specific. Prefer one concept and a concrete next step over slogans, inflated claims, metaphors, or forced enthusiasm.
- Never ask the student to write code manually. The slide or AI writes it while the student reads, decides, and directs.
- Name phases by what the student is building, such as "Feature: Write a Note," rather than by technical implementation.
- Use examples from copy-ready prompts only; do not write prompts containing unfamiliar commands or jargon. Say "start the app" instead of "start a Flask app," and "current status of the application" instead of "application state."
- If a slide directs the student to open a fresh AI chat, provide the exact message to copy, paste, and send. Never make the student invent the task.
- Add a ready-made prompt whenever a slide needs the student to act with AI.
- Ask for a choice only when a decision is necessary. Offer a clear default where possible.
- Let the student choose English or Finnish names, comments, and UI text in their own implementation. Do not turn that choice into a coding lesson.
- End every slide or completed piece of course guidance with the question: "Any questions before we move on? You can always ask later too."

## Keep the example project fixed

The course teaches the student to build Daily Notes with these four visible features:

1. Write and save a note.
2. See saved notes with their dates.
3. Delete a note.
4. Use a clean, mobile-friendly interface.

Keep the technical choices aligned with the course:

- Python 3 and Flask for the backend
- HTML, CSS, and plain JavaScript with `fetch()` for the frontend
- SQLite for stored data
- pytest for tests
- Git and GitHub for saving work

Explain Flask, SQLite, HTTP, HTML, CSS, JavaScript, SQL, and Git only at a useful high level. Do not expand the course into framework, language, database, architecture, or advanced Git theory.

## Preserve progress and decision guidance

The student's separate Daily Notes project should use:

- `progress.md` as a checklist of work to do, the current implementation status, and completed work. Mark an item complete only after the student confirms it works.
- `decisions.md` as a concise record of important choices, why they were made, and meaningful alternatives that were rejected.
- A project skill that tells future AI chats to read both files before working and to follow the recorded decisions.

Course prompts must keep these files in sync with the student's work and avoid treating an unconfirmed implementation as complete.

## When editing `index.html`

1. Read the complete target slide and nearby navigation before changing it.
2. Preserve the slide's intended phase, learning goal, feature-first language, and copy-ready action.
3. Check that the prompt is consistent with the setup and decisions established by earlier slides.
4. Keep each slide self-contained enough to follow, but do not repeat details that belong to a later phase.
5. Preserve accessible labels, buttons, copy controls, checkbox IDs, and keyboard navigation when changing markup.
6. Do not introduce external dependencies or build steps; the slideshow remains directly openable in a browser.
7. Review the rendered slide and its copy button when the change affects visible layout or interaction.
8. Confirm that all student-facing text remains English and beginner-friendly.

## Completion check

Before finishing an `index.html` change, verify that:

- the learning step is clear without technical background;
- every required AI action has an exact copy-ready prompt;
- the locked Daily Notes stack and feature scope are unchanged;
- student-project files are not mistaken for files in this repository;
- the changed slide remains navigable and interactive;
- the slide gives a short, encouraging path forward and a question prompt.
