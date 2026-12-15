# Pollstews

A small, browser-based prototype for a question game with friends. The working title is **Pollstews**.

## Run it

Open `index.html` in a browser. Sign in with the username `Spencer` and any password to see the sample games and the question bank controls. Any other username can explore the player flow. Game state is stored in that browser's local storage.

## Included in this prototype

- A sign-in screen and menu of ongoing sample games
- Game rooms with open-answer prompts, a 200-character limit, voting, and all-time standings
- Create-a-game flow with cadence, answer window, and voting-style settings
- A live days/hours/minutes/seconds countdown
- A question-bank editor shown to the `Spencer` demo account
- Responsive layout for desktop and mobile

## Current limits

This is a front-end prototype. Sign-in does not verify a password, players do not share data across browsers, and sample vote timers and round scheduling are illustrative. The demo question bank and rooms are local to one browser. Do not use this version for real credentials or private answers.

The next implementation step for a real multiplayer launch is to connect an authentication and database service, then enforce room membership, anonymous answer visibility, voting windows, score updates, and administrator-only question management on the server. Scheduling should run server-side so rounds progress even when no player has the page open.
