# Element Road Rally — Science Driving Game

A playable, single-player driving game for learning the **40 element names and symbols** on the teacher's *Element Flash Cards 2024* handout. [Play the game on GitHub Pages](https://penzini.github.io/element-lab-arcade/) once GitHub Pages is enabled.

## How to play

- The car drives forward automatically on a scrolling three-lane road.
- Read the element prompt. **Steer into the lane with the correct symbol or element name** before the answer gate reaches the car.
- Use **←/→**, **A/D**, number keys **1–3**, tap the lane buttons, or tap the track on a touchscreen.
- Dodge orange traffic cones, collect golden energy pickups, and earn coins, scores and streaks.
- After every five gates, an optional **writing pit stop** asks you to type a chemical symbol with exact capitalization. Pit stops are enabled by default and can be turned off on the home screen.
- The teacher's clue is available as optional assistance while driving. Missed answers display the correct pairing right away.

## Racing modes

- **Eight learning roads**: five new teacher-assigned elements per road, ten gates in both directions.
- **Quick Drive**: 12 random gates.
- **40-Element Grand Prix**: one gate for each element.
- **80-Gate Master Circuit**: every element both ways.
- **Retry Missed**: study the items previously missed.
- **Learn five cards first**: guided flashcards with audio for each road.

## Educational rules

- These are exactly the 40 *teacher-assigned* elements, **not the first 40 elements by atomic number**.
- Symbol capitalization matters in the typing pit stops: **Ca** is right, **CA** and **ca** are not.
- Road gates practice recognition. Pit stops and the retained original trainer provide written recall.
- An answer completed with the teacher's clue earns fewer points and does not count toward unassisted mastery.
- The game's progress is saved in each browser's local storage, not synced between devices. No server, ads, or student accounts.

## Files

- `index.html`: **Element Road Rally v3**, a standalone HTML/CSS/JavaScript driving game. Runs offline if downloaded.
- `classic.html`: preserved Element Lab Arcade v2 with guided learning, practice, mock tests, and mastery review.

## GitHub Pages publishing

The repository owner can enable GitHub Pages under **Settings → Pages → Deploy from a branch**, selecting `main` and `/(root)`. After the deployment succeeds, the game is available at **https://penzini.github.io/element-lab-arcade/**. Commits to `main` update the hosted game.

## Testing

The v3 racing interface was tested in Chromium at desktop and phone viewports. A complete ten-gate mission was exercised, including lane steering, two typing pit stops, scores and the results screen. No browser runtime errors occurred in those tests.
