# Sprint 6 Review

**Window:** 2026-11-26 21:29 (the plan's first commit) to 2026-12-10, Mountain time
**Sessions reviewed:** 15 across 2 projects (Claude Code 15, Codex 0; 28 sessions excluded at your request)
**Not visible to this review:** Figma and Figma Make in the browser, Vercel, Loom, and the peer-testing feedback exchanged in class.

Counts below are for activity inside the window only. One session file in this repo goes back to
Sep 28, so the scan's raw totals (51 sessions, 466 prompts) include earlier sprints. These numbers
are filtered to events after the plan's commit.

## Where the work lives

| Where | In the window | Shared with sdmurff |
|---|---|---|
| [lmkirkpat/lancemk_msb341](https://github.com/lmkirkpat/lancemk_msb341), public | 4 commits (Nov 26, Nov 27, Dec 10 twice): the plan, the shelved note, the plan's Changes notes, Where the work lives | Yes |
| `lmkirkpat/operation-food-critic`, private | 96 commits on 4 days (Nov 27: 10, Nov 30: 25, Dec 1: 25, Dec 10: 36) | Yes, as a collaborator |
| Prototype, live: https://food-critic-prototype.vercel.app | Deployed Dec 10, tags `prototype-deploy-1` to `-7` | Public link |
| Figma wireframe prototype (`ErSgLV2wOBzkWg3BxV3HuG`) | Built Nov 27 to Nov 30 | Link submitted on Canvas Nov 30 |

Operation Food Critic is one commit ahead of `origin` as of this review (`10038b2`, CLAUDE.md).

## When you worked

7 of 15 days had session activity: Nov 26 (plan only), Nov 27, Nov 30, Dec 1, Dec 7, Dec 8 and
Dec 10. About 9 hours of active session time in all. Commits landed on 4 days: Nov 27, Nov 30,
Dec 1 and Dec 10. Nov 28 to 29 and Dec 2 to 6 had no commits. Dec 7 and Dec 8 had short sessions
(a codebase size question and a /learn session) and no commits. Nov 30 had the most time (about
4.2 hours), then Dec 10 (about 2.1 hours).

## Where you got stuck

1. **Waiting on your partner's peer-test feedback (Dec 2 to Dec 10).** You sent your partner the
   Figma Make site on Dec 1. No feedback had come back by Dec 10, and the review's sessions show no
   project work from Dec 2 to Dec 9. Early on Dec 10 you asked what could be done while waiting,
   then deployed the prototype to Vercel and sent it to a second classmate. Ended: test 002 came
   back that afternoon and was written up from its Loom transcript. Test 001 is still waiting on
   your partner. The second test was your decision.
2. **Figma Make's limits (Nov 30 to Dec 1).** Make takes at most 2,000 characters per prompt, so
   the build kit was split into staged prompts (longest 1,742). On Dec 1 the restyle needed
   several rounds of layout fixes (left margins, the Log button under the tab bar, header spacing,
   stamp size). Make's AI credits then ran out after version 38. You asked whether to migrate or
   use Make's code editor. The agent recommended exporting the code into the repo as a throwaway
   prototype, and you accepted ("go ahead"), so `decisions/004` records the agent's
   recommendation. Ended: the export built and ran the same night, and Real mode (RM0 to RM8b) was
   built as code.
3. **Search in the revision round (Dec 10).** After R4, typing a town name opened a "restaurant"
   with the town's name, and stores and schools could be saved as restaurants. You asked for a
   change, and R5 added restaurant-only search as you type with Photon. Testing in Real mode, you
   then hit "can't connect to the map" on every name search for a place not on your list. Ended:
   a Nominatim fallback, live as `prototype-deploy-5`.

Also on Nov 27: Figma tool calls stalled during the wireframe pass. The cause was the laptop
sleeping with the lid closed, not Figma. `caffeinate -i` didn't prevent it.

## What took the most time

- **Nov 30, about 4.2 hours, 40 prompts:** seven rounds of wireframe fixes in Figma (place pages,
  live log and search, import sources, map view, profile, filters, dishes). Then the Figma Make
  build kit, and three UI directions with `/ui-taste`. You combined them into the Travel Guide
  direction: B's dial with A's Find and Guidebook.
- **Dec 10, about 2.1 hours of session time, 33 prompts:**
  - The Vercel deploy and the test 002 write-up.
  - Revision 1, R1 to R3. The agent proposed these and you accepted all three; ui-designer and
    app-builder subagents built them.
  - R4 and R5, which you added.
  - Padding and tile-spacing fixes (`prototype-deploy-6`, `-7`).
- **Nov 27, about 1.4 hours, 28 prompts:** closing the personal Sprint 2, the Figma connector
  (`decisions/002`), the flow map, and all 16 screens wireframed. Your calls that day:
  - four tabs
  - "+" goes straight to one log screen
  - the app guesses moods, and the user can edit them
- **Dec 1, about 1.2 hours:** the restyle fixes, the stove-knob dial with magnetic stops, the
  Make export, and the Real mode kit.

## Builder tools you used

| Building block | What it is | What you used this sprint |
|---|---|---|
| Skills you wrote | Skills in your own folders | ui-taste (2), plan-sprint (1), review-sprint (1), capture-lessons (1) |
| Course skills | sprint-plan, sprint-review, sprint-coach, learn, eli5 | sprint-review (1, this run); learn (1 session, Dec 8, by prompt) |
| Plugins | Skills or subagents that came from a plugin | figma: figma-use (6), figma-generate-design (3), figma-create-new-file (1), figma-generate-library (1) |
| Slash commands | Commands you typed | clear (2), mcp (1), login (1), config (1), list-agents (1) |
| Hooks | Scripts that run on tool calls | PreToolUse ran 7 times; 1 call blocked |
| Subagents | Named: from `.claude/agents`, a plugin or you | ui-designer (5), app-builder (4), web-fetch (1) |
| | Built-in: ship with Claude Code | general-purpose (1) |
| Messages to other sessions | Messages to subagents or other sessions | to subagents (18) |
| Plan mode | Plan tool calls and turns in plan mode | not used |
| Permission mode | Mode each turn ran in | bypassPermissions (116), auto (12) |
| Permission prompts and denials | Prompts you answered, calls a rule or check denied | 1 declined at a prompt |
| Where sessions ran | Interactive or non-interactive | terminal, interactive (15) |
| Worktrees | Isolated git checkouts for agents | not used |
| Memory and instructions | Files loaded and edited | CLAUDE.md and MEMORY.md loaded each session; CLAUDE.md edited 6 times, one memory file written (`redesign-taste-signals.md`) |
| Reaching outside the repo | Service CLIs, MCP servers, direct API calls | CLIs: vercel (11), gh (1), npx (61). MCP: claude-in-chrome (515 calls, mostly driving Figma Make), Figma (238). Direct calls: curl (21) |

Not used this sprint: plan mode, worktrees, Codex.

Scan version: sprint_scan 2026-10-16. The counts above come from the same session files, filtered
to the window.

## Users this sprint

| Date | What happened | Change that followed |
|---|---|---|
| Dec 1 | Your assigned peer-test partner (a classmate) received the Figma Make site | No feedback received yet; `001-msb341-peer-test.md` holds only your guesses |
| Dec 10 | A second classmate tested the Vercel build unscripted and recorded it on Loom (about 4 min 48 s) | Revision 1 in OFC `design/usability-tests/002-second-peer-test.md` › What I am changing: R1 map card (`7f39223`), R2 import claims only what you picked (`45a2d16`), R3 an empty app can add a real restaurant (`6ea5192`), each deployed (`prototype-deploy-2`) |
| Dec 10 | Your own testing of R3 and R4 in both modes | R4 Search everywhere app-wide (`prototype-deploy-3`), R5 restaurant search as you type (`-4`), fallback (`-5`), padding and tile spacing (`-6`, `-7`) |

## Learning sessions

None logged this sprint. One `/learn` session ran on Dec 8, on the course book's "Your endpoints
are public" section (08, data and APIs), starting at Proficient. No log was committed to
`learning/`, so the scan lists none. The section is Application Architecture; the sprint's work
advanced Design.

## Axis

**Design.** The work was interface and flow design: a 16-screen flow map and wireframes, a
clickable prototype, a UI direction, a peer usability test, and a revision round built from it.

## Against your plan

**Goal was:** "Make a wireframe version of my Operation Food Critic app to work on UI/UX design,
user flows, building for mobile app development, and building something that can be tested by a
broader audience."

The work matches the goal, and went past it: the prototype that was tested is a coded app on a
public URL, not only Figma wireframes. The plan's Changes notes, added Dec 10, record each change
with the date it was made. By item:

- **Clickable Figma prototype with the four flows:** done. Wireframes Nov 27 to Nov 30, link
  submitted on Canvas Nov 30.
- **Submitted for peer testing, with recorded feedback from your partner:** partly. The prototype
  went to your partner on Dec 1, but their feedback hasn't come back. The recorded feedback is
  test 002, from a different classmate.
- **A revision round from that feedback:** done. R1 to R3 from test 002, then R4 and R5 added by
  you, deployed as tags 2 to 7.

---

## Your retro

*The builder's own answers, recorded word for word.*

**Did you hit the goal?** Yes. My goal was to develop a clickable app prototype for my restaurant review app, which I did using Figma, Figma Make, and then Vercel. The second part of my goal was to iterate on my design based on peer feedback from class. I had to change who was giving feedback on my app because I didn't get the loom link from my partner in time, but I had another classmate review the app based on the same criteria, so the condition was still satisfied. I then iterated based on their feedback and made improvements to search, the home page, and onboarding.

**What did the report show you?** My bad I misunderstood your question. I didn't realize how long I spent waiting for the feedback to come through. In my head, it was only a couple of days, but the actual time period was a lot longer. This shows me that I need to do a better job of planning for backups when other people falling through could impede my progress towards deadlines.

**If the plan changed, why?** The specifics of the plan changed, but the general goal did not. I switched from using figma to figma make to vercel because I wanted to take my prototype closer to real production fidelity as the sprint went on. The wireframes were a good place to start and figma make helped get me part of the way there, but after running out of figma make credits, I needed a way to continue working on the project. Because of this, I switched to a react app deployed through vercel for final testing. I also changed my plan for who was going to test my app on the last day because I needed to iterate based on feedback, and I have yet to receive that feedback from my original partner.

**Actual difficulty:** 3 is about accurate. The difficulties I ran into were credit limits and waiting on other people, not technical challenges beyond what I could figure out.

**What will you change next sprint?** Next sprint I want to improve the user onboarding flow of my app. It's one of the most important pieces of feedback that I didn't have time to fully implement this sprint, but is essential before shipping my app for real testing.
