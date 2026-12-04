# Screen Size Checker

## Description

A small browser page that displays the current screen's width and height after the user clicks a button.

## Features

- Reads `window.screen.width` and `window.screen.height` on demand.
- Updates the page with the measured dimensions.

## Tech Stack

- HTML5 for the button and output area.
- Vanilla JavaScript for reading screen dimensions and updating the page.
- No dependencies, build step, or backend.

## Run and Verification

- Open `index.html` directly or host the folder as a static site.
- Functional check passed with a simulated 1366 × 768 screen; the output matched the expected dimensions.
- The published GitHub Pages URL returned HTTP 200.

## Repository and README Review

- The configured public repository exists at [Khizarali07/Screen-Size-Checker](https://github.com/Khizarali07/Screen-Size-Checker). Its visible file list (`README.md`, `index.html`, and `script.js`) matches the local project structure.
- The GitHub About description is “Screen Size checker simple project in html”; it could be more polished and specific.
- Both the local README and the visible GitHub README contain only the project name, so they need a concise project description, feature list, and run instructions. A local-vs-remote commit comparison was unavailable because Git is not installed or on PATH in this environment.
