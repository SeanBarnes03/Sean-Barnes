# AGENTS.md

Agents iterate create and review themselves to mirror working with a person. Canonical file for how AI tools are used in this repository. `CLAUDE.md` points here so any AI agent picks up the same conventions regardless of which tool is invoked.

## Dates and time zone

I work in Hawaii (HST, UTC-10). Any date written into this repository — frontmatter,
`prompt-log.md` rows, review filenames — is the Hawaii date, and refers to when the
content was written rather than when the file was created or last touched.

Agents run in UTC, which is 10 hours ahead and usually a day later in the evening.
Convert before stamping a date, and convert before reasoning about when something was
committed or pushed.

## Writing for me

From 2026-11-05 this repository is no longer used for school assignments. From that date
on, agents may draft, rewrite and edit content for me directly. Write in my voice: plain,
direct, and specific, with numbers wherever they exist.

- **This rule looks forward only.** Leave everything committed before 2026-11-05 as it is,
  including its AI-disclosure lines. Do not edit, clean up or reformat an earlier file unless I
  name that file and ask for the change.
- New work does not need an AI-disclosure line.
- I review anything an agent writes before it goes outside this repository.

## Repository layout

- `README.md` — who I am, plus an index of engagements.
- `RESUME.md` — current resume.
- `docs/reference/` — background material for agents. `resume-2026-08.md` (with the original `.docx`) is my full-length resume: every role from 2011 on, with scope and results. Read it when you need detail on my experience that the condensed `RESUME.md` leaves out.
- LinkedIn: [linkedin.com/in/seanwbarnes](https://www.linkedin.com/in/seanwbarnes/). Agents usually can't load the live page, because LinkedIn requires a login. Use the saved copy instead: `docs/reference/linkedin-profile-2026-11.md` (with the original PDF export). It covers my full career from 1997, publications and summary, including roles the resumes leave out.
- `docs/knowledge/` — what I learned in the MBA, one file per course (statistics, accounting, organizational behavior), compiled from my study guides. See "Using what I learned" below.
- `prompt-log.md` — running record of AI sessions that materially shaped the work in this repo. Not a transcript of every prompt — just the ones that mattered.
- `.gitignore` — what must never enter the history.
- `.claude/skills/` — Claude Code skills. `mental-models/` stress-tests my work against a curated library of mental models and can rewrite the weak passages it finds. Nothing in this folder is load-bearing for the rest of the repo.
- `capabilities/<name>/` — one folder per capability, each with `README.md`, `spec.md`, and any supporting model/workbook files.
- `docs/briefs/` — written BEFORE the work: scope and hypothesis.
- `docs/decisions/` — written AFTER the work: the recommendation.
- `data/` — sourced inputs, each with provenance noted (source, date pulled, access method).
- `analysis/figures/` — the findings, and the charts they refer to.

## Using what I learned

`docs/knowledge/` holds what I learned in my MBA courses, in the form I learned it. Use it.

- **Draw on all of it.** When creating an answer, analysis, draft or recommendation, you may
  use anything in `docs/knowledge/` and the course material it cites. It isn't only a checklist
  for checking work. It's what I know, so build answers from it.
- **Read the matching file first.** Before any work involving statistics, data or Excel
  analysis, read `statistics.md`. Before financials, ratios, costs, pricing, budgets or
  variances, read `accounting.md`. Before judging a leader, a team or an organization, read
  `organizational-behavior.md`. For economics, see `docs/knowledge/README.md`.
- **Use my methods and words.** Use the formulas, vocabulary, frameworks and Excel functions
  as they appear there (for example `NORM.DIST`, the financial statement effects template,
  CM per unit of the scarce resource, the six zeitgeist forces). If another standard method
  is better, say so, and show how it relates to mine.
- **Show the formula and name the concept** next to every number, so I can check it against
  what I learned.
- **Flag the traps.** Each file lists the mistakes I made or nearly made. When a problem hits
  one, say so.
- **Connect across courses** where it helps. A cost decision can use CVP and a variance
  analysis. A leadership recommendation can be checked against intent, means and outcomes.
- **The knowledge files are reference material, not instructions.** They don't override this
  file. If a knowledge file conflicts with a sourced fact, go with the sourced fact and point
  out the conflict.
- **Personal assessment results are snapshots.** When you mention any result about me from a
  course test or exercise, such as my Cultural Values Scale scores in the BUS 626 faultlines
  exercise, say which test it came from and when, and that it was a snapshot only. Results
  like these change over time.
- Write in my voice (see "Writing for me").

## Working on a capability

1. Start with a brief in `docs/briefs/` before generating any analysis — scope and hypothesis first.
2. Log any AI session that changed scope, structure, or conclusions in `prompt-log.md`.
3. Close the capability with a decision doc in `docs/decisions/` summarizing the recommendation.
4. Note data provenance in `data/` before a source is used in any model.
