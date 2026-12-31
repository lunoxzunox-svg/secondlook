# SecondLook

Check the answer before you act on it.

SecondLook splits an AI answer into claims and checks each one against a source you provide: content-word support, exact numbers, absolute wording, negation, and high-stakes topics (money, health, legal). It returns a 0–100 score, a per-claim verdict with reasons, and a safer version with unsupported claims marked.

## Why
AI answers fail quietly: one invented fee, dose, or deadline inside three true sentences. SecondLook makes that line visible before someone pays, takes, or signs.

## Run
Open `index.html`. No build, no API key, no server. Text never leaves the browser.

## Honest limits
Source-bound: it checks agreement with your source, not truth in the world. It does not browse. A supported claim can still be wrong if the source is wrong.

Built for BeyondTomorrow Summit, Artificial Intelligence track.
