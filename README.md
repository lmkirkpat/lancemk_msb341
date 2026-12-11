# Knack: AI creative mentor

**Your project is the tutorial.** Learn inside the work you're already doing.

> An AI mentor that teaches creative professionals and students creative software inside
> their own projects, starting with After Effects, and remembers what they've learned so
> the skills stick.

**Where to see it:** The easing slice (`specs/002-easing-slice`, shipped 2026-10-08): an After
Effects bridge (`bridge/`), an MCP mentor server (`mentor/`) and the `/ease-mentor` skill. Run
`/ease-mentor` in Claude Code from this repo with AE open; setup is in
`specs/002-easing-slice/quickstart.md`. The mentor panel inside AE (`panel/`,
`specs/003-mentor-panel`): `bash panel/install.sh`, restart AE, then follow
`specs/003-mentor-panel/quickstart.md`. Product description: `product/product-description.md`.
**Built by:** Lance Kirkpatrick, MSB 341 Product Management, BYU

## Context

Fill this in during Sprint 1 and keep it current. Every sprint is read against it.

- **My role:** Solo builder, working the beginning of the product stack: product discovery and
spec development, building features, designing flows and interfaces, and testing, plus GTM
strategy. Want to bring operational efficiency (agent workflows/automations) into how I work.
Not expecting to spend much time on pricing/business model or analytics given the current
project scope, but that could change.
- **What I am working on:** An AI creative mentor: a teaching layer that leads the teaching,
remembers what the user has learned across sessions, and builds practice so skills stick,
inside the user's own project. After Effects first, designed so other apps can be added.
See `product/product-description.md` and `decisions/002`.
- **Who it is for:** Creative professionals and students who work in Adobe Creative Cloud,
starting with solo or in-house designers like me (design role at a university department).
- **Who uses my work:** Same as the customer segment above. I'm also user #1 and test on
myself weekly.

**What changed (2026-09-21):** Dropped the student school-work-life balance direction and a
later student-club-operations idea, and narrowed to creative workflows. See
`decisions/001-narrow-to-creative-workflows.md`.

**What changed (2026-09-28):** Chose Bet A, the AI creative mentor, and dropped Bet B (the
creative-operations copilot) without testing it. Repositioned Bet A after finding that
Adobe's After Effects assistant already teaches when asked. See
`decisions/002-choose-bet-a-ai-creative-mentor.md`.

**What changed (2026-10-19):** Named the product **Knack** (tagline: "Your project is the
tutorial."). The AE panel now shows the name; its internal IDs and the `AEMentor` learner-record
folder are unchanged. See `decisions/006-name-the-product-knack.md`.

**What changed (2026-11-26):** Shelved Knack. Adobe's newest updates across Creative Cloud cover
what it set out to do, so I don't see it as a viable product. Building an AI mentor with a narrow
scope was a useful exercise, and this repo keeps that work as it was at Sprint 5's close. From
Sprint 6 on, the work is **Operation Food Critic**, a mobile app for finding restaurants, logging
and rating them, and keeping a "guidebook" of past visits. Sprint 6 focuses on UI/UX design, user
flows, mobile, and testing with a broader audience. That app's work lives in its own Operation
Food Critic repo; sprint plans and reviews stay in `sprints/` here. My role is the same: solo
builder, now leaning toward design and testing.

If your situation changes, revise this and note what changed. That is normal; a silent
mismatch between this file and your work is not.

## Where the work lives

- **Repos:**
  - [lmkirkpat/lancemk_msb341](https://github.com/lmkirkpat/lancemk_msb341), public, shared with
    sdmurff: Knack (Sprints 1 to 5) and every sprint plan and review
  - `lmkirkpat/operation-food-critic`, private: Operation Food Critic from Sprint 6 on, including
    the prototype code, the peer-test write-ups and the revision round
- **Live:**
  - Operation Food Critic prototype (Sprint 6): https://food-critic-prototype.vercel.app. It opens
    in Demo mode; add `#real` for Real mode.
  - Knack has no hosted version: the AE panel installs locally (`bash panel/install.sh`)
- **Designs:** the Sprint 6 Figma wireframe prototype,
  https://www.figma.com/proto/ErSgLV2wOBzkWg3BxV3HuG/?node-id=15-38&starting-point-node-id=15%3A38
- **Docs:** peer test 002 (a classmate's recorded session on the Vercel build) is written up in
  the Operation Food Critic repo, `design/usability-tests/002-second-peer-test.md`. The recording
  stays out of this public repo because it's the classmate's.

## What is in this repo

| Folder | What lives here |
|---|---|
| `sprints/` | One plan and one review per sprint |
| `discovery/` | Interviews, personas, what you learned about your user |
| `design/` | Flows, screens, usability test notes |
| `product/` | The work itself: code, a pricing model, a copy deck, an automation |
| `specs/` | One spec per piece of work, written before you make it |
| `gtm/` | Launch, channels, copy, experiments |
| `metrics/` | What you measure and what it says |
| `decisions/` | Numbered records of what you decided and why |

Not everyone in this course ships software. An interview, a pricing model, a landing page
draft, and a usability finding are all artifacts, and they get committed like anything else.
Use the folders that fit your role and ignore the rest.

If you build an AI feature, put its eval set in `product/evals/`. A test set is how you know
whether a change to a prompt helped or hurt.

## Running it

[If your work includes code: how to run it locally. Delete this section if it does not.]

## Sprints

Each sprint:

```bash
/sprint-plan # day one, then commit the plan
# ...do the work...
/sprint-review # last day, then commit the report and write your retro
```

## Ground rules

- **Spec before work.** For anything non-trivial, the spec's commit should predate the
work's commits.
- **Decisions get recorded.** When you make a real choice, write it in `decisions/` with the
alternatives you rejected.
- **No real customer contact details anywhere in this repo.** Anonymize people in interview
notes: "dental office manager, Provo" rather than a name and an email.
- **Keep `CLAUDE.md` current.** It is what your agent knows about your work. Stale context
produces bad output.
