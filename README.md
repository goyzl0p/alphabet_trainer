# Hebrew · Alphabet

A trainer for the names and sounds of 27 Hebrew letters. Runs offline in the browser.

[Open the app](https://goyzl0p.github.io/alphabet_trainer) · [Русская версия](README_RU.md)

<img src="screenshot.png" width="320" alt="Alphabet trainer">

## What is inside

- 27 forms: 22 letters and 5 final forms.
- Two modes: letter names and sounds.
- A timer per letter, score, streak and mistake repetition.
- An Alphabet tab with accuracy for every letter.

## Quick start

1. Open the app.
2. Type the name or the sound of the letter under the card.
3. The answer is checked at once; Enter is optional.
4. Switch the mode, tab and timer in the header.

## Quiz

- **Names:** `alef`, `bet`, `gimel`. Common spellings are accepted.
- **Sounds:** `b`, `sh`, `tz`. For letters with two readings any is accepted.
- **Timer:** off by default, 1–10 seconds per letter.
- A mistake or the end of time shows the answer and resets the streak.
- Wrong letters return to the repetition queue.

## Alphabet

- 27 cards: letter, name, sound, accuracy.
- Colour: green ≥ 80%, teal 50–79%, red < 50%.
- Sort: in order, hardest first, easiest first.

## Settings

- Interface language: Russian or English.
- Theme: light or dark.
- Final forms: on / off.
- Timer: on / off.
- Reset progress.

## For developers

<details>
<summary>Files and storage</summary>

- `index.html`, `css/style.css`, `js/app.js`. No build step, no dependencies.
- `localStorage`:
  - `hebrew_alphabet_trainer_v1` — settings, score, letter statistics;
  - `hebrew_theme_v1` — theme, shared with the other apps.
- Progress lives only in the browser.

</details>

## Limits

- No speech synthesis: only short sounds and vibration.
- Progress may not survive in a private window.
