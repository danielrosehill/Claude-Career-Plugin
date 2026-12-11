---
description: Describe a job you think would be really cool; find out if it exists, what it's called, where, what it pays, demand, skills and your fit. Typst PDF report and/or MP3 brief.
---

# /career:job-exists

Single-skill command. Runs the `does-this-job-exist` skill.

## Usage

```
/career:job-exists "<describe the job you have in mind>" [--format=pdf|mp3|both] [--geo=<markets>] [--minutes=<n>] [--out=<dir>]
```

## What it does

- Works backwards from a description to the job's real name(s), or says plainly that it is
  emerging or not a paid job yet and names the closest neighbours.
- Five parallel research lanes: names, where, pay, demand, skills and entry paths.
- Fit analysis against your profile (Career-OS `ground-truth.md`, configured profile paths or a
  memory MCP): strengths, weaknesses, rating, bridge.
- Report PDF via Typst and a two-host MP3 brief, both rendered with the `modular-research`
  plugin's scripts.
