# Sprint 6 demo script (Loom, target 3:45)

**Rules (Canvas and the course site's Sprint 6 section):** Loom only, set to "Anyone with the link". Up to
4:00, with no penalty until 4:30 (4:31 to 5:00 is −1). It covers **the semester, not just the sprint**:
product working with real content, and the four questions in order. Demo is worth 20 of the 90 points. The
same Loom is also the evidence for Output (50).

**Lessons from earlier deductions, built into this script:**

| Sprint | Lost on | What the script does about it |
|---|---|---|
| S5 (grader note) | "the notes or record for each item you finished opened in your demo, even when the live run shows it working" | Segment 3 opens the record for every Done item |
| S5 (demo) | Demo didn't open the plan to state the goal | Segment 1 opens `sprint-6-plan.md` |
| S4 next step | "Take one lesson … to the passed screen" (finish flows, don't stop midway) | Segment 2 runs log → rate → stamp → Guidebook to the end |
| S4 and S5 quality (−1 each) | Gaps left unresolved or unstated ("proven only by evals", hand-ins refused) | Say what's open out loud: partner feedback is pending, and there are two ways to open the map |
| S2 and S4 review (−3, −1) | Plan changed with no Changes note; retro didn't respond to the report | Pre-flight items 1 and 2 |

---

## Pre-flight (before you hit record)

1. ~~**Add a Changes note to `sprints/sprint-6-plan.md`**~~ Done 2026-12-10. Scroll past it in segment 1.
2. **README › Where the work lives** (this repo): list the OFC repo, https://food-critic-prototype.vercel.app,
   the Figma prototype link and the test 002 Loom. Canvas says to "list every place it lives".
3. **Make the output checkable.** `lmkirkpat/operation-food-critic` is **private, shared with no one,
   and 88 commits ahead of origin**. Either push and add the professor as a collaborator, or rely on the
   demo plus the live site. Your call; I haven't done either.
4. **Retro:** when `/sprint-review` asks "what did the report show you", name one specific finding.
5. **Browser prep:** one clean window with no Canvas or email tabs. Pre-open these tabs in order:
   - sprint-6-plan on GitHub (after pushing)
   - the Vercel site in a **phone-sized** window (DevTools device mode, iPhone)
   - the Figma prototype
   - OFC `design/usability-tests/002-second-peer-test.md`
   - OFC `prototypes/sprint-3-make/README.md` (the deploy-tag table)
   - the Knack items listed in segment 4
6. **Dry run of the live flow once.** The site returned 200 today. Search as you type depends on Photon,
   which falls back to Nominatim. Try "del ta" before recording.
7. **Use Demo mode** (the default) because it's stable: fixed 9:41 clock, south Orem. Mention once that the
   places are your real saves pooled from Instagram and Notion. That's your "real content".

---

## Script

### 1. The problem and who it's for (0:00 to 0:20). *Screen: sprint-6-plan.md*

> "I'm Lance. This semester I built two products. Right now it's Operation Food Critic, for people like me
> whose 'places to try' are scattered across Instagram saves and Notion. It pools them into one place to
> find, log and rate restaurants. This sprint's goal was a clickable prototype, peer-tested and revised."

Scroll past **Done looks like** and the **Changes** note on camera.

### 2. What it does today, start to finish (0:20 to 1:40). *Screen: Vercel site, phone frame*

1. Welcome → **Bring my saves in** → pick Instagram and Notion. Read the new line: "We pull in the
   places… Nothing's posted anywhere." Say: *"over a hundred of my real saved places."*
2. **Find** → the **"Your places on a map"** card → map → back → tap a mood → open a place.
3. **Log a visit** → turn the **stove-knob dial** to a rating → add a dish → stamp it.
4. **Guidebook** → show the new entry. *(Finish the flow; don't cut away mid-way.)*
5. Revision proof: Profile/restart → **Start from scratch** → **Add a place** → type `del ta` →
   *"Orem Del Taco, 0.4 mi"* → add it. Say: *"In the first test, an empty app had no way to add a real
   restaurant. This is the fix."*

### 3. Evidence for each Done item (1:40 to 2:20). *Open each record, about 10 s each*

| Done item | Open on screen | Say |
|---|---|---|
| Clickable Figma prototype | Figma prototype, click 2 to 3 screens (16 screens, 4 tabs) | "Wireframes first, then a Make build, then code when credits ran out." |
| Peer tested, feedback recorded | `002-second-peer-test.md` › Where they got stuck | "Test 002 is written up from the tester's Loom. My assigned partner's feedback hasn't come back yet; test 001's write-up is waiting on it." *(say this honestly)* |
| Revision round | `002` › What I am changing, then the README's deploy-tag table (`prototype-deploy-2` to `-5`) | "Five fixes, each tied to a timestamp in the test, each deployed and tagged." |

### 4. What I built this semester: the proudest parts (2:20 to 3:20)

Give each sprint about 10 s and name it out loud.

| Sprint | Show | Line |
|---|---|---|
| S1 | `discovery/interviews/` (8) and `insights.md` | "Eight interviews; 'I'd rather see a mouse on a screen moving' set the direction." |
| S2 | Knack panel in AE, or the easing eval results (`product/evals/easing/`) | "An AI mentor that teaches After Effects inside your own project, with an eval set from day one." |
| S3 | `.claude/agents/` (10 personas) and `parallel-runs.md` | "An agent team. It carried over: Food Critic runs on seven of them." |
| S4 | Panel UI overhaul (`product/mockups/ui-overhaul/` or live), installer | "A rebuilt panel and an installer that passed on three fresh Mac accounts." |
| S5 | Ask mode (`product/mockups/ask-mentor/index.html`, or a 10 s clip from your S5 Loom of the logo-shake answer) | "Ask a question about your own comp; it read the shake from a parent's expression." |
| Pivot | README's 2026-11-26 note | "Adobe's update covered Knack's core, so I shelved it and moved on." |

> Live AE is the strongest evidence but the riskiest to record. If AE isn't already warm with the
> panel loaded, use the mockups and records. Opening a record counts as evidence.

### 5. What I learned (3:20 to 3:45). *Screen: back on the app*

Use one or two of these, one sentence each:
- "Unscripted testers don't find features you don't point to: 3 of the 6 changes since the first build
  never came up, so findability became the revision."
- "Evals catch regressions cheaply, but live sessions caught every teaching bug that mattered."
- "Check what the incumbent is shipping early. Adobe's assistant was my biggest risk from week 3."

---

## Final checks before submitting
- [ ] Runtime under 4:00 (hard ceiling 4:30)
- [ ] Loom set to **Anyone with the link**; check it in a private window
- [ ] `sprints/sprint-6-review.md` committed **and pushed**; paste its GitHub URL and the Loom link on Canvas
- [ ] Submit by **11:59 PM today**. No late credit for Sprint 6.
