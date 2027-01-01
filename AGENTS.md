# AGENTS.md — ThagBandhu

## Project
ThagBandhu is a Hindi-first, voice-first scam shield for elderly and first-time smartphone users in India. Single-file web app (`index.html`), no build step.

## How to work on this repo
- Keep everything in `index.html` unless a change clearly needs a new file.
- Hindi first: user-facing copy in simple Hindi (Devanagari + Roman), English as toggle.
- Large text, big tap targets, high contrast — primary users are elderly.
- Every verdict must explain why, with matched rule IDs. No black-box answers.
- Never ask the user for OTP, PIN, password or bank details. Safety copy must say bank kabhi OTP nahi maangta.
- Demo is local-only: do not claim connection to bank, police or government systems.
- Test every example scenario end to end after changes: verdict, reasons, steps, complaint packet, language toggle, Judge Mode.

## Architecture
Voice/text input → pattern rule packs (TB-xx) → verdict engine (Safe/Savdhaan/Khatra + score) → explanation + safe steps → complaint packet + 1930 escalation.
