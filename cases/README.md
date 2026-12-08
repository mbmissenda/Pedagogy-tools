# Building Health Scenarios with Claude, and Checking Them

A one-page process map for faculty who use Claude (Anthropic) to draft health case scenarios for their courses, and who need to verify those scenarios for accuracy and bias before students see them.

**Live page:** `https://<your-username>.github.io/<repository-name>/`

## Why this exists

Faculty in health and integrative health programs often want realistic case scenarios to set their course content in context. An AI assistant can draft a fluent, realistic case in minutes. Fluency is not accuracy, though, and a case can be accurate and still lean on stereotypes or leave out perspectives.

This page treats those as two separate checks and asks faculty to run both:

- **Is it true?** Check every clinical and factual claim against a source you opened yourself.
- **Whose view is missing?** Stress-test the scenario with a panel of reviewer personas.

Then a colleague reviews it, because more eyes on a scenario help catch unconscious bias that neither the author nor the AI can see.

## The process

| Station | Who | What happens |
|---|---|---|
| Anchor | Faculty | Name the learning objective, the thinking move (recall, frame, apply, reconcile), the care setting, and the context only you have. |
| Draft with Claude | Claude, directed by faculty | Request the scenario and a numbered list of every claim it depends on, its assumptions, and where it is least confident. |
| Check every claim | Faculty | Mark each claim verified, corrected or removed against authoritative sources. Check internal consistency, currency and realism. |
| Persona panel | Claude, questioned by faculty | In a fresh chat, review the scenario through six reviewer personas and run the swap test. |
| Colleague review | A colleague | Someone whose discipline, setting or background differs from yours answers three specific questions. |
| Use, log, re-check | Faculty and students | Gather student feedback, keep a scenario record and AI diligence statement, and set a re-check date. |

## What's on the page

- A clickable process map showing who does what at each station, with rough time estimates
- Three prompts to copy: drafting, persona review, and an AI diligence statement for the scenario
- Six persona cards: the safety checker, the tradition holder, the teammate, the person in the chart, the equity reviewer, and the first-semester student
- The swap test for spotting details that rely on stereotypes
- A sample claim log, and a list of where to check drugs, herbs and supplements, evidence, guidelines, scope of practice and traditional systems
- Questions to send a colleague reviewer, and the fields for a scenario record

## A note on personas

AI personas widen what a reviewer looks for. They do not speak for real communities. When language models are asked to portray members of identity groups, they tend to produce an outsider's imitation and flatten differences within the group (Wang et al., 2025). The page asks faculty to treat persona feedback as questions to weigh, and to take questions raised by the "person in the chart" persona to real people.

## Privacy

Use fictional patients only. Never paste real patient information, chart notes or student work into an AI tool. Be careful with composites of memorable real patients: enough specific details together can identify someone.

## Using or adapting this page

The page is a single self-contained `index.html` file. It loads one web font from Google Fonts and needs no other files. It adapts to phone and desktop widths and to light and dark modes.

To host your own copy on GitHub Pages:

1. Fork this repository, or add `index.html` to a repository of your own.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your branch and the root folder, and save.
4. The page will be live at `https://<your-username>.github.io/<repository-name>/` within a few minutes.

To adapt the content, edit `index.html` directly. The persona cards are stored as a list near the end of the file, in the `<script>` block, so you can add, remove or rewrite personas there.

## AI diligence statement

This page and README were drafted with assistance from Claude (Anthropic) in collaboration with the author, who designed the process, directed the content, and reviewed and revised the final versions. The cited reference was checked against its source.

## Author

Marybeth Missenda, Associate Professor and Program Director, Integrative Health Studies, Notre Dame of Maryland University

## License

This work is licensed under a [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it for any purpose, with attribution.

## Reference

Wang, A., Morgenstern, J., & Dickerson, J. P. (2025). Large language models that replace human participants can harmfully misportray and flatten identity groups. *Nature Machine Intelligence*. Preprint available at https://arxiv.org/abs/2402.01908
