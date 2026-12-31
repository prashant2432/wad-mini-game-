# Hangman (Pure HTML & CSS — Zero JavaScript)

https://prashant2432.github.io/wad-mini-game-/

A minimalist, zero-JavaScript Hangman game built purely with HTML and CSS state machines.

## Features
- **Zero JavaScript** — No scripts, no frameworks, no libraries.
- **Discrete body parts** — Head, torso, left arm, right arm, left leg, and right leg appear one at a time in any click order.
- **Hearts chance counter** — 6 crisp hearts fade from red to gray right-to-left as wrong guesses happen.
- **Clean QWERTY keyboard** — Correct letters turn soft emerald green; wrong letters softly fade and lock.
- **Hints & progressive lifeline** — Toggleable `Show hint` clue plus an extra clue that automatically unlocks after 4 wrong guesses.
- **Locked progression** — `Next Level` stays locked until you solve the current word.

## Levels
| Level | File | Secret Word | Difficulty | Category |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `index.html` | `CODE` | Easy | Programming |
| 2 | `level-2.html` | `PIXEL` | Medium | Graphics & Design |
| 3 | `level-3.html` | `DEBUG` | Medium | Software Dev |
| 4 | `level-4.html` | `SYNTAX` | Hard | Languages |
| 5 | `level-5.html` | `SERVER` | Boss | Web & Cloud *(repeated `E` & `R`)* |

## File Structure
- `base.css` — Theme variables, clean card layout, underline word slots, 6 hearts, hint UI, QWERTY keyboard, locked Next Level button, overlays, and responsive rules.
- `artwork.css` — Minimalist line-style gallows frame and 6 non-overlapping discrete `.part-window` body-part layers.
- `logic.css` — Generic `.key-input.correct:checked` / `.key-input.wrong:checked` key states, hint drawer toggle, focus rings, and animations.
- `wrong-logic.css` — Generic threshold spacer engine (powers all 6 body parts, all 6 hearts, and the 4th-wrong-guess auto-hint) plus the `-600vh` Game Over overlay trigger.

## How to Run
Open `index.html` directly in any modern browser.
