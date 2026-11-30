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

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
