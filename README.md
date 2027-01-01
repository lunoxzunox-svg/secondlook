# SecondLook — check the answer before you act

Check an AI answer against its source. Live: https://secondlook-lunox3.vercel.app · Code: https://github.com/lunoxzunox-svg/secondlook · Demo: https://youtu.be/T275GD-nRTE

SecondLook splits an AI answer into claims (compound sentences included) and checks each one against a source you provide. Every claim gets the closest source sentence next to each claim (or a plain "no matching source sentence"), a score, and reasons: content-word support, normalised numbers/dates/units (five = 5, 4 January 2027 = 2027-01-04, two weeks = 14 days, 0.5 g = 500 mg), absolute wording, reversed negation/permission/obligation, opposite wording, swapped who-does-what ("Alice pays Bob" against "Bob pays Alice"), wrong numbers, direct contradictions ("free" against a stated charge), and high-stakes topics (money, health, legal). Abbreviations (Dr., e.g., U.S.) and bullet/numbered lists are split correctly. Editing the inputs marks the old verdict stale until it re-checks. One unsupported high-stakes claim caps the whole verdict; bad lines cannot be averaged away.

## What you get

- A 0–100 verdict: Matches the source / Check the flagged claims / Does not match the source, with a next-step list
- Score breakdown: support, numbers, wording, consistency
- Claim filter (all / supported / flagged), evidence quote per claim, invented numbers highlighted
- Only the supported lines, nothing rewritten, with copy and one-click re-check
- Copyable / downloadable Markdown report
- Samples: finance (invented fee), health (wrong dose), legal (invented cancellation/refund), clean answer
- Paste, upload or drag-and-drop `.txt` / `.md` files; re-checks as you type. Long inputs are trimmed openly (first 8,000 characters / 100 claims of the answer, first 12,000 characters / 200 sentences of the source) with the cap stated on screen, with an on-screen note when trimming happens
- **The 60-second Lie Hunt**: six timed rounds to spot the invented line, with lives, streak bonuses, score, XP levels, saved badges/best score, sound and confetti rewards, a shareable result, and a boss level that loads four traps into the checker. Using the checker (samples, sabotage, clean re-check) also earns XP and badges.

## Why

An AI answer can contain one invented fee, dose, or deadline inside three true sentences. SecondLook is deterministic, so the same input always gives the same result, and it prints the source sentence next to each claim.

## Run

Open `index.html`. No build, no API key, no server. Text never leaves the browser; the last check and game progress are kept in localStorage on your device only (clear either field to remove the saved check). Once the page is open, checking needs no server; reloading needs a connection, as no offline cache is installed.

## Limits

Source-bound: it checks agreement with your source, not truth in the world. It does not browse. A supported claim can still be wrong if the source is wrong.

## Design

"The editor's desk": a proof sheet at night instead of a SaaS template. Ruled-paper background with a lime margin line, serif display type with a drop cap, a pinned off-white note taped to the board, a rotated lime ticker strip, dashed perforated game tickets, stamp-style verdicts, ruled notebook textareas, offset flow steps with outlined serif numerals, and a tilted paper closing sheet. Three colours only (near-black #0A0C07, off-white #F2F2E9, lime #C8F31D); hierarchy uses transparency tints of those same colours. Motion respects prefers-reduced-motion. Keys 1-4 switch samples; "Use this version and re-check" keeps only supported lines and re-scores. Negation (safe vs not safe), direction words (rose vs fell), Markdown headings/bold/links, and Rupiah amounts (Rp500.000 = Rp 500 ribu = Rp0,5 juta) are handled. The cleaned version contains only supported lines, never rewritten or source text passed off as the answer. Indonesian gratis/berbayar contradictions checked across the whole source (not just the closest sentence), must-to-may / wajib-to-boleh obligation weakening, dawn/dusk bound to the open/close verb it belongs to, source labels ("Log:", "News:") ignored when checking who does what, short meaningful "and/dan" pieces split as their own claims, may-to-will certainty strengthening, some-to-all scope widening, keyword stuffing, repeated-line dilution, paraphrases (without charge = free, shuts at six in the evening = closes at 6pm, 11 and younger = under 12), and important source lines omitted from the answer (including harm and contrast lines such as severe side effects) are handled; omitted lines are listed and cap a clean verdict. Keyword piles with no sentence structure, reversed cause and effect ("cancer causes smoking" against "smoking causes cancer"), and plain-language reasons with no internal codes are handled; the Lie Hunt runs six 10-second rounds and its clock pauses while the tab is hidden.

Built for BeyondTomorrow Summit, Artificial Intelligence track.
