# Experimentation Plan (Module 5)

## Get your documents ready
- **From M3, your hypothesis sentence:** Based on Spotlight-exposed Wanderers churning 22 points less than non-exposed Wanderers, I believe that removing decision paralysis with curated Spotlight picks for Wanderers and Casual Browsers will result in more of them finding and starting a film, and lower churn, as measured by a 10% relative increase in browse-to-play conversion (about 41% to 45%). I will protect Power User weekly sessions (4.8×) and will make a go/no-go decision after 8 weeks of exposure against a holdout group.
- **From M3, your primary success metric & guardrail metric:** Primary success metric

Browse-to-play conversion for Casual Browsers and Wanderers. This is the share of users who browse titles and then start playing one.

Guardrail metric

Power Users' sessions per week, currently 4.8×.
Rule: It must not drop below 4.8×.
- **From M4, the feature you scoped in your PRD this is what you're testing:** A1 · Spotlight Curated Rail. It's a hand-picked homepage rail that bypasses the algorithm.

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** A1 · Spotlight Curated Rail: a hand-picked homepage rail of 8 to 12 titles that bypasses the algorithm. It sits on the first screen of Home, and a viewer gets from the rail to playing in at most 2 taps.
- **Persona pull your M2 persona:** A Wanderer or Casual Browser: a subscriber who opens StreamLine without a title in mind and wants to be guided to something worth watching. Power Users are protected as a guardrail, not targeted.
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** Wanderers and Casual Browsers will start and finish a film inside StreamLine by choosing from Spotlight's curated picks, instead of leaving to Google, asking friends or opening a curated rival. Removing decision paralysis should lift browse-to-play conversion and lower churn.
- **Primary success metric the one number that defines success, from M3:** Browse-to-play conversion for Casual Browsers and Wanderers: the share of users who browse titles and then start playing one.
- **Baseline rate today's rate of your primary metric, from your M3 data:** About 41% today
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** Power Users' sessions per week, currently 4.8.

It must not drop below 4.8.
Any statistically significant drop is a stop signal, so we investigate and pause the rollout.
Second guardrail: the 30+ minute watch rate among people who press play. It guards against curated picks driving plays that people abandon.
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** +4 percentage points (41% → 45%), which is +10% relative. This is the M3 target. Anything smaller isn't worth the editorial cost of running the rail.
- **Sample size per arm use the calculator in the builder, baseline + MDE:** 2,404 users per arm, about 4,808 in total. This assumes a 41% baseline, +4 pts MDE, 95% confidence and 80% power. Check it against the builder's calculator, which may round slightly differently.
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** Split: 50/50. Exposed users see the Spotlight rail and the holdout sees today's Home.

Duration: 8 weeks. That covers 8 weekly cycles, well above the ≥ 2 minimum. It matches the M3 decision window and is long enough to see whether the first-week lift fades. Results are read only at the end of week 8.
- **Significance threshold p < 0.05 is standard, explain any deviation:** p < 0.05, the standard. There's no deviation, and it's the threshold the 2,404-per-arm sample size is built on.

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** Home as it exists today, with the normal rows and no Spotlight rail. A Wanderer or Casual Browser opens StreamLine with no title in mind and faces a 15,000-title catalog with weak discovery tools. The M2 research says this "produces overload instead of satisfaction", so they freeze and leave to decide elsewhere.

What the M3 funnel shows this experience produces:

Almost 30% of visitors leave the homepage without selecting a title.
Only 48% of those who browse reach a details page, so more than 50% never reach a title they're interested in.
Numbers dip further at start-playing and at the 30+ minute watch mark.
Browse-to-play conversion is about 41%.
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** Add the Spotlight Curated Rail (A1) to Home, and nothing else.

Home with the Spotlight rail: The rail heading, the subtitle "Hand-picked by our editors this week", and 8 to 12 horizontally scrolling cards of identical size. Two cards show in full and the third is half visible, with no scrollbar. Each card has a poster, a title (up to 2 lines) and a two-line metadata block: YYYY · Xh YYm, then the genre.
Title view: Back button, large poster, title, one metadata line YYYY · Xh YYm · Genre, and a Play button.
"Now playing" confirmation: The message, poster and title, a progress bar stub and a "Back to home" button.
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:** App version and build, on the same platforms (mobile, web, TV).
The recommendation engine and the algorithmic rows.
Static rows (Continue Watching, Trending now).
Search, filters and the title page layout, apart from the new title view the rail opens.
The player and playback.
Notifications and emails, including no Digest Email (A6).
Onboarding, pricing and the catalog.
Test window: both arms run at the same time.

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** I believe that adding A1 · Spotlight Curated Rail, a hand-picked homepage rail that bypasses the algorithm, for Wanderers and Casual Browsers (subscribers who open StreamLine without a title in mind and want to be guided to something worth watching) will result in them starting and finishing a film inside StreamLine by choosing from Spotlight's curated picks, instead of leaving to Google, asking friends or opening a curated rival, as measured by a +4 pt change in browse-to-play conversion (41% → 45%) within 8 weeks. We will protect Power Users' sessions per week throughout the test.
- **Your shipping criteria (filled in):** Ship: If browse-to-play conversion for Casual Browsers and Wanderers improves by ≥ +4 pts at p < 0.05, and Power Users' sessions per week stay at or above 4.8. Any statistically significant drop in that guardrail is a stop signal.
Iterate: If the direction is positive but the lift is below the MDE.
Kill: If the primary metric shows no improvement or moves negatively.
Read date: Fixed at the end of 8 weeks, with no results reviewed before then.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** The hardest parameter to define was MDE, as it governs what success looks like, how small of an improvement can be considered success took some time to decide and I had to change it few times before reaching a final number
