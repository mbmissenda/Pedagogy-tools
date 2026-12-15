# Integrative Health Adventure: Dice and Scorecard

A dice roller and running scorecard for the choose-your-own-adventure game on facilitators and barriers to integrative health practice (Module 5, Integrative Care Models). It replaces the separate Google Doc/Word character sheet, so students stay inside Canvas while they play.

**Live tool:** https://mbmissenda.github.io/Pedagogy-tools/ih-adventure-scorecard/

## What it does

- **Dice:** a D20 roller (or any die size, see options below).
- **Character:** students choose one of three roles. Each has a superpower they can use twice; the button applies its points automatically and counts down.
  - Complementary Health Practitioner, The Patient–Practitioner Relationship: +2 clients/patients, +1 satisfaction
  - Biomedical Practitioner, The Evidence Informer: +2 clients/patients, +1 sustainability
  - Integrative Health Clinic Manager, The Collaborator: +2 clients/patients, +1 sustainability
- **Scores:** clients/patients (with progress toward the goal of 30), patient/client satisfaction, sustainability, and diversity/accessibility, each with + and – buttons or typed values.
- **Inventory:** checkboxes for the list of practitioners, physical plan for the clinic, and plan for patient flow and team building.
- **Copy my results:** copies a text summary to paste at the end of the game. If the browser blocks copying, it shows the text to select manually.
- **Start over:** tap twice to clear the scorecard (no pop-up dialogs, which can freeze embedded pages).

## How the score follows students between Canvas pages

Canvas doesn't store anything. The scorecard saves to the student's own browser (`localStorage`, key `ih-adventure-score-v1`). Every game page embeds the same tool, so each embed reads the same saved score. Nothing is sent to a server, and no login is needed.

Limits:

- The score stays on one device and one browser. Students should play on one device.
- Private or incognito windows may clear the score when closed.
- If a browser blocks storage in embedded frames, the tool shows a notice asking the student to jot scores down.

## Embedding in Canvas

On a game page **with** dice (replace the old dice iframe):

```html
<iframe title="Dice and scorecard" src="https://mbmissenda.github.io/Pedagogy-tools/ih-adventure-scorecard/" width="100%" height="860" style="border: 0; max-width: 480px;" loading="lazy"></iframe>
```

On a page **without** dice (for example, the first game page where students choose a character):

```html
<iframe title="Your adventure scorecard" src="https://mbmissenda.github.io/Pedagogy-tools/ih-adventure-scorecard/?dice=0" width="100%" height="720" style="border: 0; max-width: 480px;" loading="lazy"></iframe>
```

## Options (URL parameters)

| Parameter | Effect |
|---|---|
| `?dice=0` | Hide the dice; show only the scorecard |
| `?sides=6` | Change the die (default is 20) |

Combine with `&`, for example `?sides=6`.

## Accessibility

Labeled controls, keyboard operable with visible focus, screen-reader announcements for score changes and dice results, and color contrast above WCAG AA.

## Files

- `index.html`: the whole tool in one self-contained file (no external dependencies).
