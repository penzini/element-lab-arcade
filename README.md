# Element Road Rally — Science Driving Game v4

A playable, single-player driving game for learning the **40 element names and symbols** on the teacher's *Element Flash Cards 2024* handout. [Play the game on GitHub Pages](https://penzini.github.io/element-lab-arcade/) once GitHub Pages is enabled.

## How to play

- The car drives forward automatically on a scrolling three-lane road. **The course accelerates** as answers are correctly completed.
- Read or **listen to the full question**. **Steer into the lane with the correct symbol or element name** before the answer gate reaches the car. The 🔊 button replays the complete question, including the chemical symbol spelled letter by letter.
- Use **←/→**, **A/D**, number keys **1–3**, tap the lane buttons, or tap the track on a touchscreen.
- Dodge orange traffic cones, collect golden energy pickups, and earn coins, scores and streaks.
- After every five gates, an optional **writing pit stop** asks you to type a chemical symbol with exact capitalization. Pit stops are enabled by default and can be turned off on the home screen.
- The teacher's clue is available as optional assistance while driving. Missed answers display the correct pairing right away.

## Difficulty and narrated questions

Select **Easy**, **Normal** (default), or **Hard** on the starting screen. Each setting starts at a different speed, then progressively reduces the time before answer gates reach the car as correct answers accumulate. Later learning roads also accelerate. The live pace appears on the racing dashboard in **seconds per gate**. The **Gentle movement** accommodation overrides acceleration with a steady slower pace.

**Spoken prompts** reads the *entire question* aloud automatically on every gate in both directions. The replay button also works when automatic speech is turned off. Symbols are spoken as individual letters (e.g., Fe as F–E) so speech does not reveal the corresponding element name. The writing pit-stop prompt is spoken too. When narration is active, the gate does not cross before it completes (or its time-out protection releases it). Speech requires a supported browser/device voice.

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

- `index.html`: **Element Road Rally v4**, a standalone HTML/CSS/JavaScript driving game. Runs offline if downloaded.
- `road-rally-v3.html`: archived playable v3 before acceleration and expanded audio.
- `classic.html`: preserved Element Lab Arcade v2 with guided learning, practice, mock tests, and mastery review.

## GitHub Pages publishing

The repository owner can enable GitHub Pages under **Settings → Pages → Deploy from a branch**, selecting `main` and `/(root)`. After the deployment succeeds, the game is available at **https://penzini.github.io/element-lab-arcade/**. Commits to `main` update the hosted game.

## Testing

The v4 interface was checked in Chromium on desktop and mobile. An accelerated six-gate test verified automatic full-question narration, replay, lane choices, a spelling pit stop, error-free progression, and the pace dropping from 8.4 to 7.9 seconds per gate after four correct answers. Actual voice quality depends on the device/browser's available English voices.
