# Zero Trust Based Behavioral Biometrics for Secure Online Examination Systems

A web-based online exam system that checks a student's identity during the whole exam, not only at login. It follows the "never trust, always verify" idea.

## What it does
- Calibration: records typing speed, key press time (dwell time), time between keys (flight time), and mouse speed to create a baseline profile for each student.
- During the exam: compares live behavior with the baseline and calculates a deviation score.
- Risk score: goes up when behavior differs too much from the baseline, or when the student switches tabs or has webcam problems.
- Auto-termination: a very high risk score ends the exam and logs the reason.
- Admin dashboard: shows students, risk scores, a deviation chart, and violation logs.

## Risk score weights
Dwell time 40%, flight time 25%, typing speed 20%, mouse speed 15%.

## Tech stack
React, TypeScript, Node.js / npm, Webcam API

## How to run
1. npm install
2. npm run dev

## Notes
- The demo uses sample data. Example results in the project report are only examples and are not measured accuracy.
- This is my MSc final project at PSGR Krishnammal College for Women (Bharathiar University), March 2026.
