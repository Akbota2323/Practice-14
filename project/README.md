# Smart Campus Room Availability Checker

Web app that checks whether a campus room is available for a requested
time slot. All data is fictional.

## Acceptance criteria
- AC1: start time is in the future
- AC2: duration is > 0 and <= 120 minutes
- AC3: overlapping bookings are unavailable
- AC4: blocked room is unavailable
- AC5: result is clear; bookings remain unchanged
- AC6: invalid inputs show understandable feedback

## Setup
1. Install Node.js 18+
2. `npm install`
3. `npm run dev`  (opens at http://localhost:5173)

## Run tests
`npm test`

## Project structure
- `src/` — application source code
- `README.md` — setup and test instructions

## Team
- <Akbota> — author
- <Aidana> — reviewer