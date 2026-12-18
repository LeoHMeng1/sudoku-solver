# Sudoku Solver

A lightweight, single-file HTML/CSS/JavaScript web app for entering, scanning, saving, and solving 9×9 Sudoku puzzles step by step—complete with Gemini-powered image extraction, clue locking, conflict detection, and automatic rule verification.

## Features

- **Interactive 9×9 Grid**
  - Navigate with click or arrow keys (`↑`, `↓`, `←`, `→`).
  - Enter clues with `1–9`; clear cells with `Backspace`, `Delete`, or `0`.
  - Real-time **conflict detection** highlights duplicate digits in any row, column, or 3×3 box.
- **Clue Locking & Manual Solve Mode**
  - Lock initial clues to protect them while entering manual guesses (color-coded separately from solver entries).
  - Unlock anytime with **Edit Clues**, or restore the board with **Reset to Clues**.
- **Step-by-Step & Full Solver**
  - **Step by Step**: Advance one cell at a time with color-coded highlights and a live reasoning log (`only candidate in cell`, `only candidate in row`, `only candidate in column`, `only candidate in block`, and `try-out`).
  - **Solve**: Instantly completes the puzzle (or finishes the remaining steps if a step-by-step session is already in progress).
  - **Auto-Verification**: Automatically checks that all 81 cells are filled (`1–9`), all rows/columns/3×3 boxes are valid, and no initial clues were altered.
- **Camera Scan & Photo Upload (Gemini API)**
  - Capture a puzzle directly from your device camera (**Scan Camera**) or select an image file (**Upload Photo**).
  - Sends the image from your browser to the Gemini API (`gemini-3.5-flash-lite`) using structured JSON output to populate and lock the grid automatically.
- **Save, Load & Export**
  - **Save Clues** / **Load Clues**: Download and reload puzzle clues as JSON files (also accepts raw 81-character puzzle strings using `0` or `.` for blanks).
  - **Export Puzzle** / **Copy Output**: Generate and copy the current or solved state as JSON containing both the 81-character string (`puzzle81`) and the 9×9 matrix (`grid`).
- **Single-File Architecture**
  - Everything lives in `sudoku.html`—no build tools, frameworks, or backend server required.

## Getting Started

1. Download or clone this repository.
2. Open `sudoku.html` directly in any modern web browser (or deploy it easily via **GitHub Pages**).
3. Enter a puzzle manually, load a saved JSON file, or set up your Gemini API key to scan/upload a photo.

### Using Camera Scan or Photo Upload

1. Click **API Key** in the top-right corner.
2. Paste your Gemini API key and click **Save**.
   - The key is stored locally in your browser's `localStorage` under `sudoku_gemini_api_key` and is only sent directly from your browser to the Gemini API endpoint.
3. Click **Scan Camera** or **Upload Photo** to extract digits from an image.

> **Note:** Camera access (`getUserMedia`) requires a secure context (`https://` or `http://localhost`). If unavailable, the app automatically falls back to the file picker.

## Controls Overview

| Group | Button | Description |
| :--- | :--- | :--- |
| **Input & Clues** | `Scan Camera` | Opens the device camera to capture and read a puzzle image. |
| | `Upload Photo` | Uploads an image file and extracts clues via Gemini. |
| | `Save Clues` | Downloads the current initial clues as a JSON file. |
| | `Load Clues` | Loads clues from a JSON file or an 81-character string. |
| | `Lock Clues` / `Edit Clues` | Locks initial clues before solving, or unlocks them to edit. |
| **Solve & Grid** | `Step by Step` | Places one digit per click with reasoning in the log. |
| | `Solve` | Solves the entire puzzle (or completes remaining steps). |
| | `Reset to Clues` | Clears manual and solver entries while keeping locked clues. |
| | `Clear Grid` | Resets the entire board and unlocks clues. |
| **Export** | `Export Puzzle` | Outputs the 81-character string and 9×9 matrix as JSON. |
| | `Copy Output` | Copies the generated JSON output to your clipboard. |

## Recommended GitHub Topics

`sudoku-solver` `web-app` `gemini-api` `step-solve` `camera-scan` `photo-upload` `json-save-load` `single-file-html`
