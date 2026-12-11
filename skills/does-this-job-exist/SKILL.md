---
name: does-this-job-exist
description: Context-aware exploration of a job the user imagines. The user describes what they think would be a really cool job; the skill works backwards to whether it exists, what it is called, where it exists, what it pays, what demand is like, what skills it needs, and how well the user fits it (strengths, weaknesses, the bridge), then delivers a Typst PDF report and/or a two-host MP3 audio brief. Use on "does this job exist", "is there a job where I…", "I think a cool job would be…", "what would this job be called", "explore this career idea", or /career:job-exists.
disable-model-invocation: false
allowed-tools: Read, Write, Edit, Agent, WebSearch, WebFetch, Bash
---

# Does this job exist?

Description of an imagined job → is it real, under what name → where, pay, demand, skills →
the user's fit → report PDF and/or MP3 brief. First written 2026-12-11.

The user describes the work, not a title. Never anchor on the first title that comes to mind:
the point is to find every name the job goes by, including the ones the user has never heard.

## Inputs

`$ARGUMENTS` (all optional):

- The job description itself (often dictated, often long). If absent, ask for it in one line:
  "Describe the job you have in mind: what you'd do all day, for whom, and what makes it appealing."
- `--format=pdf|mp3|both` — default `both`.
- `--geo=<markets>` — markets to research for pay and demand. Default: the user's location and
  remote, from the profile.
- `--minutes=<n>` — MP3 length, default 12.
- `--out=<dir>` — where the exploration folder goes (see step 0).

## 0. Setup

**Clock:** `date +%Y-%m-%dT%H:%M:%S%:z` before any research. That is `started`.

**Output folder**, first match wins:
1. `--out`.
2. The current directory is a git repo whose `CLAUDE.md` says it holds job explorations:
   `explorations/YYYY-MM-DD-<slug>/` at its root.
3. A Career-OS workspace (`${CAREER_DATA_DIR}/config.json` → `WORKING_FOLDER`):
   `${WORKING_FOLDER}/explorations/YYYY-MM-DD-<slug>/`.
4. Otherwise ask where it goes.

`<slug>` is a short kebab-case label for the idea (not a job title; the title is unknown yet).

**User profile** (needed for the fit analysis). Gather from every source that exists, in order:
1. `${WORKING_FOLDER}/ground-truth.md` and the resume it points to.
2. A `profile` path in the exploration repo's `CLAUDE.md` or in
   `~/.claude-plugins/career/does-this-job-exist.json` (`{"profile_paths": [...], "memory_namespaces": [...]}`).
3. A memory MCP, if one is connected: recall the user's background, skills, experience,
   constraints and preferences (namespaces from the config file above if set).
4. Nothing found: ask the user to paste or point to a CV. Do not run the fit analysis on guesses.

Write what you used to `profile-sources.md` (paths, memory IDs). Never copy personal details
into the plugin; they stay in the exploration folder.

**Renderers** come from the `modular-research` plugin (`danielrosehill/Claude-Modular-Research-Plugin`):
`scripts/render_pdf.sh` (pandoc → Typst → PDF) and `scripts/podcast_tts.py` (Gemini multi-speaker
TTS → MP3). Resolve its root as its own skills do: installed plugin path, else the `plugin_clone`
in `~/.claude-plugins/modular-research/config.json`, else `gh repo clone` it into a scratch dir.
Its `podcast` config block (model, voices, API key reference) applies here.

## 1. Brief (`brief.md`)

- **The user's description, verbatim.**
- **Decomposed:** core activities (verbs), the output or product, who it serves, setting
  (employer type, solo, remote), what makes it appealing to the user (the non-negotiables),
  what they did not say (seniority, employment vs contract).
- **Search vocabulary:** 10–20 terms: candidate titles, the activities as phrases people put
  in job ads and LinkedIn headlines, adjacent fields, industry jargon.
- **Markets** for pay and demand.
- **Assumptions.**

Ask one clarifying question only if the description could mean two different jobs.

## 2. Research (parallel agents)

Launch these in one message, `model: sonnet`, each with the brief, its output path and the rule
"cite every claim with a URL and access date; mark each Confirmed (seen in a source) or Inferred;
state your model ID in your summary". Notes go in `notes/NN-<lane>.md`, sources appended to
`sources.md`.

1. **Existence and names.** Does this job exist? Search postings, LinkedIn titles, professional
   bodies, occupational taxonomies (O*NET, ESCO, ISCO, national classifications). Return every
   title it goes by, ranked by how closely it matches the description, with live example postings
   and named people who do it now. Classify the closest match:
   - **Exists as described** — a recognised role.
   - **Exists under another name** — real, but the user would not have found it by searching their words.
   - **Exists as part of a role** — a slice of a broader job; name the parent roles.
   - **Emerging** — a handful of postings or practitioners, no settled title.
   - **Not a job (yet)** — nobody is paid for this as such; name the closest paid neighbours and
     whether it is better pursued as a freelance offer, a business or a pitch to an employer.
2. **Where it exists.** Countries and cities, sectors, employer types and named employers that
   hire for it; remote-friendliness; whether it is mainly employment, contract or self-employed.
3. **Pay.** Ranges per market and seniority for the top 2–3 titles, from postings, salary
   platforms and official statistics; contract or day rates where relevant. If the career
   plugin's `salary-research` cache has a matching entry under 90 days old, use it.
4. **Demand and outlook.** Posting volume and trend, hiring signals, official projections,
   exposure to automation or AI, and what is driving growth or decline.
5. **Skills and entry paths.** Required and nice-to-have skills, credentials, tools; how people
   actually got into it (career histories of the practitioners found in lane 1, where public).

When agents return: read every note, open the URLs behind load-bearing claims (title, verdict,
pay, demand), resolve conflicts, retry once for a lane that came back thin. An empty search that
should have hit is a suspect search: retry with the vocabulary from the brief before concluding
the job does not exist.

## 3. Fit analysis (`fit.md`) — done by you, not an agent

Map the user's profile against lane 5's skill list:

- **Strengths** — what they already have that the job needs, each tied to evidence in the profile.
- **Weaknesses and gaps** — what is missing, how big each gap is (weeks / months / years), and
  whether it is a hard requirement or a nice-to-have.
- **Transferable angle** — the unusual combination they bring that a typical candidate does not.
- **Fit rating** — Strong / Good / Stretch / Long shot, with one paragraph saying why.
- **Constraint check** — location, hours, pay floor, employment type from the profile against
  lanes 2–3. A constraint that rules the job out is stated plainly.
- **Bridge** — the 3–6 concrete next steps (a course, a portfolio piece, a person to contact,
  a title to search for on job boards), ordered by leverage.

Be honest about weaknesses; this is for the user, not a cover letter.

## 4. Report (`report.md`)

Take `completed` (`date` again) when synthesis is done. Front matter, in the modular-research
format (every field renders):

```yaml
---
title: "<the best title found, or 'An unnamed job'>"
subtitle: "Does this job exist? <the idea in one line>"
kicker: "CAREER EXPLORATION"
date: YYYY-MM-DD
author: "<user name from profile>"
researched_by: "Claude Code · <model name> (<model id>), agents <model> (<id>)"
started: "YYYY-MM-DD HH:MM:SS ±HH:MM"
completed: "YYYY-MM-DD HH:MM:SS ±HH:MM"
sources_count: "<N> sources, accessed YYYY-MM-DD"
method: "5 research agents in parallel; load-bearing claims checked against cited pages; fit analysis against the user's profile"
requested_by: "<user name>"
abstract: |
  <verdict, the name(s), pay headline, demand headline, fit rating: 3–5 sentences>
---
```

Body, in order:

1. **The verdict** — the classification from lane 1, the title(s) to search for, confidence.
2. **At a glance** — table: titles | where | pay range | demand | fit.
3. **What the job is called** — every name, ranked, with example postings and practitioners.
4. **Where it exists.**
5. **What it pays** — table per market; say what each figure is (base, total, day rate) and its source.
6. **Demand and outlook.**
7. **What it takes** — skills, credentials, entry paths.
8. **Your fit** — strengths, weaknesses, transferable angle, rating, constraint check.
9. **The bridge** — next steps.
10. **Open questions.**
11. **Sources** — numbered `[1]`… in order of first citation: title, publisher, date, URL, accessed.

## 5. Outputs

**PDF** (`pdf` or `both`):

```bash
<modular-research-root>/scripts/render_pdf.sh <dir>/report.md <dir>/<Slug>-job-exploration.pdf
```

Check the PDF, not the exit code: `pdftotext -layout <pdf> - | head -40` shows title, provenance
and abstract with no raw markup.

**MP3 brief** (`mp3` or `both`): write `<dir>/podcast-script.md` following
`<modular-research-root>/skills/run/references/podcast.md` (two hosts, write for the ear, the
report is the only source, `--minutes × 150` words). Shape: cold open with the user's idea in
their own words → "so, does it exist?" → names → where and pay → demand → the fit, candidly →
the bridge → what we don't know. Render with `podcast_tts.py` to `<dir>/<Slug>-job-exploration.mp3`
in the background, then run that reference's duration and volume checks.

## 6. Save

- In a git repo: add a line to the repo's `README.md` index (date, idea, verdict, title found,
  fit), commit `Exploration: <title or slug>` and push.
- In a Career-OS workspace: offer `/career:log-role` for the best title (stage `planning`).
- Delivery (email, Drive) only when asked or when the user's standing instructions say so.

## Report back

The verdict and title in one line, the fit rating, the PDF and MP3 paths (and GitHub link if
pushed), the MP3 length, and the open questions. Nothing else.
