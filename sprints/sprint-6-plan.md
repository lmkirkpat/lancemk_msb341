# Sprint 6 Plan

**Goal:** Make a wireframe version of my Operation Food Critic app to work on UI/UX design, user
flows, building for mobile app development, and building something that can be tested by a broader
audience. The work lives in the separate Operation Food Critic repo.

**Why this:** Knack got basically sherlocked by Adobe with their newest updates across the creative
suite. Learning to build an AI mentor with a specific scope and focus was a useful exercise, but I
don't see it being viable as an actual product, so I don't want to spend more time on it and want to
explore other new ideas. I've always wanted to try app development, and this project is set up for
me to explore both a new development paradigm and rapid, feedback-based iteration at the same time.

**Done looks like:**

- [ ] A clickable Figma prototype with wireframes for simple app flows that let a user do simple
      onboarding, find a restaurant, log/rate it, and view their "guidebook" log history
- [ ] The prototype submitted for peer testing in the MSB 341 class, and recorded feedback from the
      peer I'm partnered with after they test my "app"
- [ ] A revision round on the prototype based on that feedback

**Predicted difficulty:** 3

**Changes:**

Added 2026-12-10 to record changes made during the sprint, with the date each was made. The work
and its records are in the Operation Food Critic repo (its `sprints/sprint-3-plan.md` is this
sprint).

- Nov 27: Wireframes are drawn in Figma by the ui-designer agent through the Figma connector
  (OFC `decisions/002`), not by hand. The flow map settled on 16 screens in four tabs and one log
  screen that "+" opens directly. Moods are guessed by the app and can be edited. All 16 screens
  were wireframed and wired that day.
- Nov 30: After seven rounds of wireframe fixes, the Figma prototype link went to Canvas for
  peer-test pairing. The same day I started a higher-fidelity build of the same flows in Figma
  Make from a staged prompt kit, with my 106 real saved places as its data and a Travel Guide
  restyle. Item 1's Figma wireframe prototype stays as it is.
- Dec 1: Make's AI credits ran out after version 38. I added magnetic stops to the stove-knob
  rating dial by hand, then moved the code into the repo as a throwaway prototype
  (`prototypes/sprint-3-make/`, OFC `decisions/004`). Waiting for credits or editing by hand were
  too slow to fit the sprint. Real mode was built there as code: the real clock and location,
  photos, dish search, Home Screen install, a street map, and Save from a link. My peer-test
  partner got Make's published site (v38 plus the dial fix, git tag `sprint3-peer-test`) instead
  of the Nov 30 Figma link.
- Dec 10: My partner's feedback hadn't come back, and I wanted the newer build tested too. I
  deployed the prototype to Vercel (https://food-critic-prototype.vercel.app, tag
  `prototype-deploy-1`) and ran a second, unscripted peer test with another classmate on Loom
  (OFC `design/usability-tests/002-second-peer-test.md`). Item 2's recorded feedback is that
  test. The write-up for my partner's test (`001-msb341-peer-test.md`) waits on their feedback.
- Dec 10: The revision round (item 3) is based on test 002's findings: R1 a map card on Find,
  R2 the import claims only sources you picked and says what you get, and R3 an empty app can
  add a real restaurant (`prototype-deploy-2`). I then extended it twice after trying it myself:
  R4 makes Search everywhere work the same in every place search (`prototype-deploy-3`), and R5
  shows real restaurants as you type, nearest first (`prototype-deploy-4`, plus a fallback in
  `prototype-deploy-5`). Each fix is checked in Chrome in both modes
  (OFC `design/mockups/sprint-3/revision-1.md`).
