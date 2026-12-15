---
layout: ../layouts/Page.astro
title: 'Bangkok Plot Check: write-up, Sagnik Ghosh'
description: 'Write-up for the General Machines Founding Team Engineer, Generalist assignment.'
---

# Bangkok Plot Check: write-up

Sagnik Ghosh · Founding Team Engineer, Generalist · General Machines

![Bangkok Plot Check: a plot drawn on the zone map, and its allowed space and design in 3D among the real buildings](/bangkok-plot-check-writeup/images/app-map-3d.jpeg)

## At a glance

| Item | Detail |
| --- | --- |
| Live tool | [bangkok-plot-check.vercel.app](https://bangkok-plot-check.vercel.app) |
| Code | [github.com/sagnik26/bangkok-plot-check](https://github.com/sagnik26/bangkok-plot-check) |
| Zone | ย.9 (high-density residential), Bangkok City Plan 2013 |
| Building types | Condominium, office |
| Output | The rules with clauses, the allowed space in 3D among the real buildings, up to three designs (Biggest, More garden, Tower), each with a pass/fail checklist |
| Stack | React and TypeScript (Vite), three.js WebGPU, MapLibre, Clipper2, Web Worker, Vercel |
| Transcripts | [docs/ai-sessions](https://github.com/sagnik26/bangkok-plot-check/tree/main/docs/ai-sessions) |

## 1. Live link

[https://bangkok-plot-check.vercel.app](https://bangkok-plot-check.vercel.app)

## 2. Repo

[https://github.com/sagnik26/bangkok-plot-check](https://github.com/sagnik26/bangkok-plot-check)

Release: [v1.0.0](https://github.com/sagnik26/bangkok-plot-check/releases/tag/v1.0.0), the same code I submitted *(release page added 15 Dec)*

## 3. How I approached it

> *In short: a zone ย.9 plot check that cuts each floor from the real plot outline, checks it separately, and shows it in 3D among the real buildings.*

### What I understood

**A quick check for a Bangkok developer or landowner, before they pay an architect.**

- Draw a plot on the map, and the tool shows what you could build there under the zone ย.9 rules.
- See the building in 3D among the real buildings around it.
- Find out early if the plot won't work.

**My approach:** any plot you draw shows the correct building, and a plot that can't work gets flagged before anyone spends time on it.

**I made these calls:**

- **Zone:** ย.9 was the AI's suggestion, because the road, height and setback rules there visibly change the building's shape. I went with it.
- **Plan:** the 2013 Bangkok plan, since the new one is still a draft.
- **Conflicting sources:** I took the strictest reading.
- **Plots:** real places from OpenStreetMap. The demo outlines are examples, not legal parcels.
- **Surroundings:** real buildings and roads. Most have no height in the map data, so the tool guesses one from the building's size, only for the picture.

### What I did, and why

**Research, then rules, then plan, then UX, then build.**

- I built two features and later took them out: a section-cut view and click cards on buildings. Neither was pulling its weight yet.
- I'm proudest of the 3D view: the building appears among its real surroundings as soon as you finish drawing the plot.

### Technical decisions, and why

**It's a browser tool that draws 3D, so speed mattered from the start, and I wanted WebGPU.**

- Plain three.js with its WebGPU renderer, which falls back to WebGL2. I asked why we'd need a React binding for three.js, and we didn't.
- I asked whether the tool needs a server. It doesn't, so it's a static React app on Vercel, with MapLibre and free OpenFreeMap tiles.

| Part | Choice | Why | Not chosen |
| --- | --- | --- | --- |
| App | Vite, React, TypeScript, static | Quick to build and deploy, no server that can fail | Next.js |
| 3D | Plain three.js, `WebGPURenderer` | WebGPU where available, WebGL2 if not | react-three-fiber |
| Map | MapLibre GL, OpenFreeMap tiles, own draw code | Free, no API key | Terra Draw; 3D inside the map |
| Polygon maths | Clipper2 | Concave shapes, floors that split | Own clip code |
| Heavy calculation | Web Worker | The page keeps responding | Main thread |
| Surroundings | Base-map vector tiles (OpenStreetMap) | Real buildings and roads, fast CDN | Overpass (returned errors) |
| Tests, hosting | Vitest, Vercel | | |

**Before any code, I asked for a fallback for each risk.**

- The biggest risk was odd plot shapes, because a wrong shape can still look convincing. I took a separate checker that measures the finished floors without the cutting code.
- Every edge that faces a road can be marked, not just one: ignoring a second road would be looser than the law.
- Parking sits in the lower floors and counts in both floor area and height.
- The allowed space is calculated floor by floor:

![How the allowed space is calculated: plot outline, setback per edge, cut the strip off, drop thin parts, stack the floors, separate checker](/bangkok-plot-check-writeup/images/allowed-space-steps.png)

The checker shares no code with the cutting steps, so a geometry bug shows up as a failed check.

**The surroundings come from the same map tiles as the base map.**

- When I saw the 3D city, I asked how accurate it is. The outlines are real, but most heights are guessed from building size.
- That's fine for a picture, not for shadow or view studies, and the tool says so.

**For speed, I asked up front how we'd measure performance.**

- I checked the frame rate again before the city restyle.
- The heavy calculation runs in a Web Worker, the buildings are merged into a few meshes, and the 3D view redraws only when something changes.
- I caught the map flickering when I dragged the bar between the map and the 3D view, and we fixed it.

### What's still wrong, and what I'd do next

**The thing I worry about most is a rule I read wrong.**

| Issue | What it means |
| --- | --- |
| A misread rule passes every check | The design builder and the checker read the same rules file, so the design still says it fits. That already happened three times here: the cl. 54 setback, the "why" lines the AI made up, and the office parking count. A test caught none of them. Each time, someone reread the law. |
| Office parking count | The law counts only office rooms. The tool counts every floor except parking, so it asks for more spaces than the law does. That's on the safe side, and the README says so. |
| Surroundings depend on OpenFreeMap | I've seen the tiles time out once. The tool now waits longer and tries again, but if the tile server is slow, the 3D city comes up empty. |
| No warning about existing buildings or lanes *(found after submitting, added 15 Dec)* | The tool assumes a cleared site but doesn't say so. If a plot covers a lane or cuts through a building, there's no warning, and the 3D view can draw the new building through the old one. The size, height and setbacks for the drawn outline don't change. Tracked in [issue #24](https://github.com/sagnik26/bangkok-plot-check/issues/24). |

**With another week, I'd:**

- write the rule checks again straight from the law text, apart from the builder's rules file, so a misread rule fails somewhere
- fix office parking with a proper office-room share
- measure the speed again on the current build

## 4. Transcripts

> *In short: one Claude Code session, from the first MCP connection through planning. The AI invented rule reasons; rereading the law caught them.*

The AI did the rules research well, but after it, it invented some data: most of the "why" lines next to each rule were its own explanations, not the law's. I didn't trust them, so I asked "all these data verified from source or you have invented?" and then "re-read and verify once". The reread showed that the law states only three of the reasons. I had it mark the rest in the tool as explanations, not law. The same reread also caught the office parking count.

The transcripts are one Claude Code session, split at its first automatic summary point. Each part has the raw log and a readable view in the [same folder](https://github.com/sagnik26/bangkok-plot-check/tree/main/docs/ai-sessions).

| Part | Time (IST, 8 Dec 2026) | Contents | Raw transcript |
| --- | --- | --- | --- |
| 1 | 14:26 to 15:34 | Connecting to the MCP server, the brief, the zone, the rules research, the plan and its risks | [part 1](https://github.com/sagnik26/bangkok-plot-check/blob/main/docs/ai-sessions/part-1-connect-zone-rules-plan-raw.jsonl) |
| 2 | 15:34 to 17:01 | Tech stack research, the code structure, the writing rule, the design references | [part 2](https://github.com/sagnik26/bangkok-plot-check/blob/main/docs/ai-sessions/part-2-stack-docs-design-raw.jsonl) |

## 5. My setup

> *In short: Claude Code for research, planning and code; a Grok bot for scheduled research.*

| Question | My answer |
| --- | --- |
| Tools, models and agents | Mostly Claude: Claude Code (CLI) with Claude Opus 5.5, for research, planning and code. I also run a Grok bot for scheduled research, for example it builds my content engine on X. |
| How I run them | For this assignment, everything ran in Claude Code on my laptop, from research to code. The setup is in the table below. |
| Monthly spend | About $20 to $30 overall. |
| Most ambitious thing built mostly with AI | I recently launched [macdoc](https://macdoc.space/), a CLI tool that monitors your Mac, finds space and cleans it up, and helps you plan memory for a new project. AI helped build it, but it couldn't tell me what was worth building or how to keep it simple for users. That judgement came from me. |
| Getting up to speed | I use a hybrid approach. With a new topic, I first do the research myself until I have a basic understanding of what the thing is. Then I build it with AI. |
| 3D, vision, diffusion, local models | Intermediate experience with 3D models. I'm now experimenting with local models, to add support for them in macdoc. |

| Setup part | What I used in this assignment |
| --- | --- |
| MCP servers | General Machines, Chrome DevTools (checks in a real browser), Mobbin (design references), TinyFish (search) |
| Skills | `3d-web-experience`, `humanizer` |
| Rules file | `.claude/rules/writing-ste.md`, which keeps every document in simplified technical English |
| Hooks and memory | A fact-forcing hook that makes the agent state facts before it creates files or runs destructive commands; memory files that carry decisions across sessions |
| Process | One branch and one pull request per change, CI on each PR (lint, types, import layers, tests, build), a Vercel deploy on each merge |

## 6. Best project

[macdoc](https://macdoc.space/), recently launched.

A self-paced project. All of the planning and product decisions, from the idea to what to build, were mine. Claude wrote the code.

## 7. About me

I'm a Software Engineer at Sony, building PlayStation API services and web and mobile experiences in React, React Native, TypeScript, Node.js, Python, C++, GraphQL and AWS. Before that, at P360, I worked on a healthcare product used by more than 20,000 doctors in over 45 countries, shipping Node.js and PostgreSQL APIs with a React frontend. I'm also building scalable, reliable agentic workflows.

- Résumé: [Google Drive](https://drive.google.com/file/d/1AaORnoAyjel9NkNs7mt7Vp22g4mVtaeB/view?usp=sharing)
- LinkedIn: [linkedin.com/in/sagnik-ghosh26](https://www.linkedin.com/in/sagnik-ghosh26/)
- X: [x.com/Sagnik_26](https://x.com/Sagnik_26)
- GitHub: [github.com/sagnik26](https://github.com/sagnik26)
- Portfolio: [sagnikghosh.in](https://sagnikghosh.in/)
