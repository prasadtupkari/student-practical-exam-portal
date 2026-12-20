# Student Practical Exam Portal

Static GitHub Pages portal generated from the supplied Excel workbook.

## Files
- `index.html` — student-facing portal
- `data/students.json` — student records
- `data/timetable.json` — batch-wise timetable

## Publish
In the GitHub repository, upload `index.html`, the `data` folder and this README to the repository root. Then enable GitHub Pages from Settings → Pages → Deploy from a branch → main → /(root).

## Data update
When the Excel workbook changes, regenerate both JSON files from the latest workbook and replace the files in `data/`.

## Privacy
This repository and its JSON files are public. Anyone can download all included student fields, regardless of the dropdown interface. Do not include personal or confidential data unless authorized for public disclosure.
