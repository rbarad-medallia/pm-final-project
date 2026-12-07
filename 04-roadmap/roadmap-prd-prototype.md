# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Scored with Value (1 to 5, impact on browse-to-play for Wanderers and Casual Browsers) and Effort (1 to 5) for a team of 2 engineers and 1 designer on a 3-week sprint. High value = 4 or 5. Low effort = 1 or 2. Primary metric: browse-to-play conversion. Guardrail: Power Users' sessions per week must stay at or above 4.8×. Interactive version: [`roadmap.html`](roadmap.html)._

### Scoring

| ID | Feature | Value | Effort | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| A1 | Spotlight Curated Rail | 5 | 2 | Quick Win | Core | Now | A hand-picked rail replaces the 15,000-title scroll, attacking decision paralysis directly and lifting browse-to-play for Wanderers. |
| A2a | “Why You’ll Love This” Label (v1: Spotlight rail only) | 4 | 3 | Major Project | Core | Now | An editor-approved one-line reason on each rail card tells Wanderers which film is worth their time, the signal they lack today. |
| A2 | “Why You’ll Love This” Label (full rollout) | 4 | 4 | Major Project | Core | Next | Extends the reason line beyond the rail; costs more because AI text needs quality control at catalog scale. |
| A3 | Hidden Gem Badge | 4 | 2 | Quick Win | Core | Next | Signals which lesser-watched films are worth starting, but Wanderers lean toward trending titles, so validate after A1 before scaling. |
| A4 | Mood-Based Entry Point | 4 | 3 | Major Project | Explore | Later | Could cut paralysis for people with no title in mind, but adds a step at login and is unproven, so it waits for A1 results. |
| A5a | Personalized Spotlight Queue (v1: rule-based) | 4 | 3 | Major Project | Core | Next | A rule-based “Your Spotlight” short list drawn from the curated set personalises picks without an ML model, which fits a 2-engineer team. |
| A7a | Curator Byline (v1: name, photo and bio on Spotlight cards) | 4 | 2 | Quick Win | Core | Next | A named human behind each pick builds trust at the moment a Wanderer chooses, cheaply, on top of the A1 rail. |
| A5 | Personalized Spotlight Queue (full AI rollout) | 5 | 5 | Major Project | Core | Later | A full AI taste profile is the best long-term cure for decision paralysis but is too large for 2 engineers this quarter. |
| A6 | Spotlight Digest Email | 4 | 3 | Major Project | Adjacent | Later | A weekly picks email targets the fading Month 3 retention, but its personalised picks depend on A5a. |
| A7 | Curator Profiles (full follow and feed) | 4 | 4 | Major Project | Adjacent | Later | Following a curator gives viewers a reason to return after the week-1 lift fades, but it only pays off if A7a shows a named curator lifts browse-to-play. |
| A8 | Watch Party (Spotlight) | 1 | 5 | Time Sinker | Explore | Cut | Group viewing does not help anyone choose a film, so it won't move browse-to-play, and it is the heaviest build in the backlog. |
| A9 | Advanced Filter Engine | 2 | 2 | Fill-In | Core | Later | Filters suit people who already know what they want (Power Users), not Wanderers, so it is a distraction this quarter. |
| A10 | Offline Download | 1 | 4 | Time Sinker | Adjacent | Cut | Offline viewing has nothing to do with choosing a film and brings heavy download-rights and storage work. |

### Now

Cycle 1 (3 weeks): one quick win plus the first shippable version of one major project. The only Value 4 or 5 explore bet (A4) does not take the second slot, because A2a is the major project that directly adds the missing “is this worth my time” signal.

- **A1 · Spotlight Curated Rail (Quick Win).**
  - *Ships:* A hand-picked Spotlight rail on the homepage for mobile, web and TV, refreshed weekly by editors, shown to the Spotlight-exposed cohort with a holdout group kept back.
  - *Done when:* End of Week 1. The rail is live, the holdout is in place, and browse-to-play and Power Users' weekly sessions show on the dashboard.
- **A2a · “Why You’ll Love This” Label, v1 (Major Project, first version).**
  - *Ships:* An editor-approved one-line reason on every Spotlight rail card. AI drafts the line, an editor approves it, and nothing unapproved can be shown. It opens on tap on mobile (no hover there) and on hover or focus on web and TV.
  - *Done when:* End of Week 3. Every rail title carries an approved reason, the label is live for the exposed cohort, and Power Users' sessions are still at or above 4.8×.

### Next

Cycles 2 and 3. Scoped, not started.

- **A2 · “Why You’ll Love This” Label, full rollout:** Extend reasons beyond the rail to browse rows and title pages, with automated quality checks on AI text.
- **A3 · Hidden Gem Badge:** Define the quality signal (for example critic score plus completion rate), design the badge, and test it against trending titles for Wanderers.
- **A5a · Personalized Spotlight Queue, v1:** A rule-based “Your Spotlight” list ordered by taste cluster from watch history, drawing only from the curated set.
- **A7a · Curator Byline, v1:** Show the curator's name, photo and one-line bio on every Spotlight card, plus a simple page listing that curator's picks. Test it by splitting the exposed cohort into bylines and no bylines, to see whether a named curator lifts browse-to-play.

### Later

The biggest lane: explore bets and the rest of the backlog, including Fill-Ins.

- **A5 · Personalized Spotlight Queue, full AI rollout:** Each viewer gets an AI-built taste profile and a queue that keeps improving. *Request source:* Product vision, building on the Module 2 finding of weak discovery tools.
- **A4 · Mood-Based Entry Point (explore bet):** A viewer picks a mood in one tap and sees a Spotlight rail that fits. *Request source:* Module 2 journey map, stage 1 (viewers arrive weary and skeptical).
- **A6 · Spotlight Digest Email:** A weekly email of three picks brings viewers back and helps hold Month 3 retention. *Request source:* Module 2 journey map, stage 4 (weekly picks), and the Module 3 retention fade.
- **A7 · Curator Profiles, full follow and feed:** Viewers follow curators and get a feed of their new picks, giving a reason to come back after the first-week lift fades. Starts only if A7a lifts browse-to-play and there are enough curators. *Request source:* PM review of this roadmap, building on the Module 2 journey map, stage 3 (a named curator replaces engagement-driven scrolling).
- **A9 · Advanced Filter Engine (Fill-In):** Power Users can narrow by decade, language and runtime. *Request source:* Power Users, the guardrail segment, not the Wanderer persona.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| A8 | Watch Party (Spotlight) | Time Sinker. Synchronised viewing and chat is the heaviest build and does nothing for the choosing problem or browse-to-play. |
| A10 | Offline Download | Time Sinker. Downloads are unrelated to choosing a film and bring heavy download-rights and storage work for no gain on the primary metric. |

### Now lane mix (70 / 20 / 10)

- **Now lane: 100 / 0 / 0.** Both Now items (A1, A2a) are Core. With only two slots, a 70 / 20 / 10 split cannot be shown, so the target is held across the whole roadmap instead.
- **Whole roadmap, excluding Cut (11 items): about 73 / 18 / 9.** Core: A1, A2a, A2, A3, A5a, A5, A7a, A9 (8). Adjacent: A6, A7 (2). Explore: A4 (1).

_____

## Module 4 · Lab 1 responses

### Your strategic anchors
- **Persona (M2), who are you solving for?:** A Wanderer or Casual Browser: a subscriber who opens StreamLine without a title in mind and wants to be guided to something worth watching. (Power Users, who already know what they want, are not the target. We protect their engagement as a guardrail.)
- **Primary success metric (M3), your leading indicator:** Browse-to-play conversion for Casual Browsers and Wanderers, meaning the share of users who browse titles and then start playing one.
- **Moment of misery (M2), the specific friction blocking the goal:** Decision paralysis. They open the app, face a 15,000-title catalog with weak discovery tools, and freeze: the research describes this as a catalog that "produces overload instead of satisfaction" (Module 2 Product Health & Insights Summary). With nothing signalling which films are worth their time, they cannot choose, so they leave the platform to decide what to watch.
- **Guardrail metric (M3), what must not drop or break:** Power Users' sessions per week, currently 4.8×

### Scan the backlog & set a human baseline
- **My instinctive highest-impact picks before Claude (2 to 3 feature IDs + why they move my M3 metric):**
  - **A1 Spotlight Curated Rail:** It will help Wanderers discover pre-curated, higher-quality titles, increasing browse-to-play conversion.
  - **A3 Hidden Gem Badge:** We have a huge volume of content, and helping viewers find the hidden gems in it can become a go-to place for Wanderers to check, which would increase browse-to-play conversion.

### Override with your evidence
- **Where did you override Claude? (feature + old vs. new score or lane + why):** Curator Profiles (A7) was on the Cut List but I expect a major impact on browse-to-play conversion, so I asked for it to be moved out of the Cut List. It was split into A7a Curator Byline (Value 2 → 4, Effort 2, Cut → Next) and A7 full follow and feed (Value 2 → 4, Effort 4, Cut → Later).
- **Did Claude over-value a Sales/Eng request your M2 interviews don't support?:** No, it matched the M2 interviews.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Curator Profiles.

### Check the roadmap before you ship
- **My Now lane: one major project + one quick win, and what each ships:** A1 and A2 (partial). A1 ships the hand-picked Spotlight rail; A2a ships editor-approved “Why You’ll Love This” labels on the rail.
- **My 70 / 20 / 10 check: mix reported in the file matches what I intend to ship:** Yes, it does.
- **What I cut, and the “no” I'm protecting the scope from:** A8 and A10.
- **My Later backlog: explore bets and requests I'm parking, and where each came from:** A4, A5, A6, A7, A9 (sources are listed in the Later lane above).

_____

## PRD snippets

**Title:** Spotlight Curated Rail (A1) · **Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype

### 1. The big picture

**Vision.** Replace the 15,000-title scroll with one small, hand-picked set, so every Wanderer who opens StreamLine can choose a film worth their evening in seconds, without leaving the platform.

**Press release.**

> **StreamLine launches Spotlight, a hand-picked rail that ends the "what do I watch?" scroll.**
> StreamLine today introduced the Spotlight rail, a short set of great films chosen by editors and placed on the first screen of the homepage. For viewers who open the app with no title in mind, a 15,000-title catalog with weak discovery tools has meant overload instead of satisfaction: almost 30% of visitors leave the homepage without selecting a title, and only 48% of those who browse reach a title page.
>
> Spotlight swaps the scroll for a small trusted set. A Wanderer sees 8 to 12 picks, recognises one at a glance, and starts watching within two taps, instead of leaving for Google, a friend's text or a curated rival. The goal is to lift browse-to-play from about 41% to 45%, while Power Users keep their 4.8× weekly sessions.

**Success metrics.**
- **Primary:** Browse-to-play conversion for Wanderers and Casual Browsers, +10% relative (about 41% to 45%), with a go / pivot / kill call after 8 weeks of exposure against a holdout group.
- **Guardrail:** Power Users' sessions per week must not drop below the current 4.8×.

### 2. The details

**User stories**

1. **As a** Wanderer who opens StreamLine with no title in mind, **I want** a short hand-picked rail on the first screen, **so that** I can choose without scanning 15,000 titles.
   - *Acceptance criteria:* The rail heading and at least the first 2 cards are visible on a 375×812 screen without scrolling, with the 3rd card half visible so it is clear the rail scrolls. The rail holds 8 to 12 titles, in the same order for every exposed viewer.
2. **As a** Casual Browser, **I want** to recognise each pick at a glance, **so that** I can decide in seconds and not leave to ask Google or a friend.
   - *Acceptance criteria:* Every card shows a poster and a title. All cards are exactly the same size, and year, runtime and genre follow one format on every card. Tapping a card opens its title view in 1 tap. No unplayable title is ever shown.
3. **As a** Wanderer who has picked a film, **I want** to press Play straight from the title view, **so that** I start watching without leaving StreamLine.
   - *Acceptance criteria:* Play is visible without scrolling. Pressing it shows the "Now playing" confirmation. From the rail to playing takes at most 2 taps.

**Screens to build (exactly 3)**

| # | Screen | UI elements |
|---|---|---|
| 1 | **Entry point:** Home with the Spotlight rail | App bar (logo, Home tab) · "Spotlight" rail heading · subtitle "Hand-picked by our editors this week" (Should) · 8 to 12 horizontally scrolling cards of identical size, sized so 2 show in full and the 3rd is half visible (no scrollbar), each with a poster, a title (up to 2 lines) and a two-line metadata block (Should): line 1 `YYYY · Xh YYm`, line 2 the genre · static context rows above and below the rail: Continue Watching (Should) and Trending now (not built, placeholder) |
| 2 | **Feature core:** Title view | Back button · large poster · title · one metadata line in the same format, `YYYY · Xh YYm · Genre` (Should) · Play button |
| 3 | **Success:** "Now playing" confirmation | "Now playing" message · poster and title · progress bar stub · "Back to home" button |

**Functional requirements** (from the Must Haves)

| # | Rule | Measure |
|---|---|---|
| FR1 | The rail is on the first screen of Home (M1) | Heading and 2 full cards visible at 375×812 with no scroll, and the 3rd card about half visible as the cue that the rail scrolls. No horizontal scrollbar is shown. |
| FR2 | The rail is a fixed, editor-picked set (M2) | 8 to 12 titles, identical order for every exposed viewer, zero per-viewer inputs |
| FR3 | Each card shows poster and title (M3) | 100% of cards; title shown in up to 2 lines |
| FR4 | A card opens the title view (M4) | 1 tap; Play visible without scrolling |
| FR5 | Play starts the film from the title view (M4) | Rail to playing in at most 2 taps |
| FR6 | Only playable titles are rendered (M5) | 0 cards for titles flagged unavailable; the rail re-renders from the rest |
| FR7 | Cards and buttons are easy to hit and read | Touch targets at least 44×44 px; text contrast at least 4.5:1 in light and dark |
| FR8 | Cards are uniform: one size and one metadata format (M3) | 100% of cards have identical width and height, whatever the title or genre length. Metadata is always line 1 `YYYY · Xh YYm` (runtime as hours and 2-digit minutes, for example `2h 04m`) and line 2 the genre, each on a single line that never wraps. Text that doesn't fit is cut with an ellipsis. |

**Smart behaviors**

| Situation | Outcome |
|---|---|
| Exposed viewer opens Home | The rail shows in the first screen with every playable title |
| Viewer taps a card | The title view opens in 1 tap |
| Viewer taps Back from the title view | Returns to Home with the rail still scrolled where they left it |
| Viewer presses Play | The "Now playing" confirmation shows the chosen title |
| A title is unplayable at render time | It is dropped and the remaining titles show, with no dead card |
| Fewer than 6 playable titles remain (Should) | The whole rail is hidden and Home shows its normal rows |
| Viewer is in the holdout (Should) | No rail is shown, so browse-to-play can be compared |
| Viewer taps "Back to home" on the confirmation | Returns to Home |

**Technical constraints (what not to build).** No external APIs: titles are hard-coded fictional data. No login or accounts. State lives in memory only, the equivalent of `useState`: no storage, no backend. No real video playback, only the confirmation screen. No personalisation, no analytics SDK, no editor tool.

### 3. The logistics

**Features out** (from Won't Have): curator name, photo and bio (A7a) · "Why You'll Love This" reason line (A2a) · personalised or AI ordering (A5a, A5) · mood entry (A4) · Hidden Gem Badge (A3) · digest email (A6) · a full editor tool or scheduling screen · autoplay trailers and rotating hero banners · filters, Watch Party and Offline Download.

**Edge cases**
- A title goes offline after the editors publish: removed at render time. If fewer than 6 remain, the rail is hidden.
- A poster fails to load: show a plain tile with the title, so the card still works.
- A very long title or genre (for example "The Cartographer's Daughter" or "Documentary"): the title wraps to 2 lines and is cut with an ellipsis after that, the genre stays on one line, and the card keeps the same size as every other card. A short one-line title leaves its 2-line space empty, so tiles still line up.
- Missing or odd metadata (no genre, runtime under 1 hour): use the same format (`0h 58m`) or leave the line blank, but never reflow the card.
- The viewer presses Play twice: one confirmation, not two.
- Power Users: the rail must not push Continue Watching off the first screen (Should), because their 4.8× sessions are the guardrail.
- **Safety / hallucination guard:** No AI-written text appears on any card. Every title, year, runtime and genre comes from editor-entered data, and the prototype uses clearly fictional titles. If AI-drafted reasons are added later (A2a), they stay hidden until an editor approves them.

**Decision log**
1. **Fixed editor list, with no personalisation, byline or reason line in v1.** This lets any lift in browse-to-play be credited to curation alone, and keeps the build small enough for 2 engineers and 1 designer in Week 1. Byline (A7a) and reasons (A2a) are tested next, one at a time.
2. **Holdout and event tracking are Should for the prototype, but required before launch.** They don't help the viewer choose, so they stay out of the prototype. They are needed to measure the 10% lift, so they move into the Module 5 experiment plan.

**Evals**

| # | Target | Type | Pass bar |
|---|---|---|---|
| E1 | Time-on-task: Home to pressing Play | Time on task | At most 30 seconds for at least 4 of 5 Wanderer test users |
| E2 | Browse-to-play in prototype testing | Conversion | At least 45% of browsing test sessions start a Spotlight film (the M3 target, against a 41% baseline; directional with a small sample) |
| E3 | Safety triggers | Safety | 0 unplayable cards shown in the normal, 3-offline and 7-offline states, and 0 AI-written text on screen. At launch, Power Users' sessions per week below 4.8× in the exposed group pauses the rollout. |

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

Prototype: [`04-roadmap/prototype.html`](prototype.html)

It demonstrates the core flow of the Spotlight rail: a Wanderer sees 10 hand-picked films on the first screen of Home, taps one, and presses Play within 2 taps, with offline titles dropped and the rail hidden when fewer than 6 are playable.
