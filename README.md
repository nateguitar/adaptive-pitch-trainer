# Pitch Trainer

An adaptive frequency-discrimination ear-training tool. Two sine tones play in
sequence; you decide whether the second was higher or lower in pitch. The
interval between them shrinks as you improve, automatically calibrating to your
personal threshold.

## How it works

- **2-down / 1-up adaptive staircase** (Levitt, 1971), converging on your 70.7%-correct threshold
- Step size refines as the test progresses (×2/÷2 → 10¢ → 3¢ → 1¢)
- Threshold = average of the last 6 reversals
- Pure sine tones (600 ms, 400 ms gap) with a 10 ms / 30 ms fade envelope
- Reference pitch and direction randomised every trial — nothing to memorise
- Session history saved locally and charted over time

## Usage

It's a single self-contained `index.html` — no build step, no dependencies.
Open it in a browser, or host it as a static page.

## Settings

- **Wait for me to continue** — pause after each answer until you press Continue
- **Delay between questions** — auto-advance pacing (Immediate to 3 s)
