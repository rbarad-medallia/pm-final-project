# GTM Launch Plan · StreamLine (B2C)

| Field | Value |
|---|---|
| Feature | A1 · Spotlight Curated Rail. A hand-picked homepage rail of 8–12 editor-chosen titles that bypasses the algorithm. It sits above the algorithmic rows on the first screen of Home, and a viewer can get from the rail to playing a film in 2 taps. |
| Goal | Engagement: deepen use among existing subscribers so Wanderers stop leaving. |
| Launch tier | **M, owned multi-channel.** No paid media, no press. |
| Rollout | Global release to every active subscriber except a fixed holdout, until the Month 3 read. |

## What changed from the first draft

- **Tier L → M.** Paid influencers and the press note are cut, so the launch is owned channels only.
- **"Available to everyone" → "rolling out."** The holdout means the release isn't universal.
- **Email is targeted, the rail is not.** The email goes to the Wanderer / Casual Browser segment. The rail goes to everyone outside the holdout.
- **Success metrics are holdout comparisons, not pre/post.** The test is complete, so launch needs a control to read the north star.
- **Labels move to week 3.** "Why you'll love this" labels aren't in launch copy.

## Goal & Audience

- **Goal:** Engagement. The problem is who stays, not who signs up. Wanderers freeze in a 15,000-title catalog and leave, so deepening use among existing subscribers addresses the churn.
- **North star:** Month 3 retention, exposed vs holdout. The first-week lift (10–15%) is the only evidence so far. About 50% of users are still lost by Month 3, and the Month 3 result is not yet in the repo.
- **Target audience:** Wanderers and Casual Browsers, defined in [launch-segments.md](launch-segments.md). Power Users are a guardrail, not a target.
- **Reach:** the rail reaches every active subscriber except the holdout. The email reaches only the Wanderer / Casual Browser segment, minus the holdout and Power Users.

## Holdout

- **Size:** 5–10% of Wanderers and Casual Browsers, plus 5% of Power Users. The Power User slice is the guardrail's control.
- **Owner:** Marketing owns the holdout list. Data confirms that it is enforced in every send and in-app targeting.
- **Assignment:** fixed at launch, never reassigned.
- **Exclusions:** the email, CRM, push, and targeted in-app messages. Organic social is public, so the holdout can see it. Document that in the readout.
- **Duration:** the holdout stays in place until the Month 3 read.

## Channels

| # | Channel | Audience | What goes out | Owner |
|---|---|---|---|---|
| 1 | Launch email | Wanderer / Casual Browser segment, minus holdout and Power Users | One send at launch with a reason to open now: "this week's editor picks" | Marketing |
| 2 | Home rail (in-app) | Every active subscriber except the holdout | Rail with the subtitle "Hand-picked by our editors this week" and "rolling out" copy | Engineering ships; Editorial picks |
| 3 | "Why am I seeing this?" link | Rail viewers | Links to the help article | Engineering |
| 4 | Help-centre article, support brief, FAQ, macros | Support agents and customers who ask | How editor picks work, what the rail is, why a film leaves | Support (proposed owner; name needed) |
| 5 | Organic social | Public, cannot be targeted | Short-form video of the rail and an editor explaining one pick, posted from week 1 | Marketing schedules; Design makes the video |

**Cut:** paid micro-influencers, the press note, and any influencer-facing assets. Influencers can't say "early access" or "cooking soon" without a true basis, and public teasers would reach the holdout.

## Enablement & Assets

- Support brief, FAQ, and macros: what the rail is, how editors pick titles, why a film may disappear.
- Launch email and in-app rail copy. No "why you'll love this" labels at launch.
- Help-centre article on how editor picks work.
- Short-form demo video for organic social (week 1+).
- Holdout list and email segment list, from [launch-segments.md](launch-segments.md).

## Ownership & Budget

- **PM:** the plan, the launch decision, the post-launch metrics, and the week-8 and Month 3 calls.
- **Editorial lead:** the rail picks, the subtitle, the rotation cadence, and the removal policy for titles that leave the catalog. Also the "why you'll love this" label copy for week 3.
- **Marketing:** the launch email, the email segment, the holdout list (owner), and the organic social schedule.
- **Data:** confirms holdout enforcement in every send and in-app targeting. Also builds the readout queries for the metrics below.
- **Engineering:** the Home rail release, holdout assignment, exposure logging, the "Why am I seeing this?" link, the week-3 labels, and automatic removal of unavailable titles.
- **Design:** the short-form demo video.
- **Support:** the help article, support brief, FAQ, and macros. *(proposed; name needed)*
- **Legal:** sign-off on claim wording and on disclosure for any future paid work. *(counsel not named)*
- **Budget:** $0 paid. Any paid spend is a separate decision after the Month 3 read.

## Timeline

- **Phase 1 · Prep (weeks −2 to −1):** Support briefed and help article drafted. Editorial finalises the first set of picks and the rotation policy. Marketing finalises the launch email and the segment and holdout lists. Engineering finishes the holdout assignment and exposure logging. Design finishes the short-form video.
- **Phase 2 · Launch (week 0):** Rail goes live to everyone except the holdout. Launch email goes to the targeted segment. Organic social does not go out at launch.
- **Phase 3 · Post-launch (weeks 1–8):** Organic social starts in week 1. "Why you'll love this" labels land in week 3. Track browse-to-play and the guardrail weekly. Week-8 decision call.
- **Month 3 read (about week 13):** the north-star readout. Holdout stays in place until this read.

## Success Metrics

| Metric | Type | Target | Source |
|---|---|---|---|
| Month 3 retention, exposed vs holdout | North star | Higher than holdout at Month 3. Target to be set before launch from the power calculation. | Data |
| Browse-to-play, Wanderers and Casual Browsers, exposed vs holdout | Leading indicator | +4 pts (about 41% → 45%) at p < 0.05 | Data |
| Power User sessions per week, exposed vs holdout | Guardrail | At or above 4.8 | Data |
| Rail re-engagement: exposed Wanderers who tap the rail again within 14 days of a first visit | Secondary | Tracked, no target. Tests the "risk of silence" premise. | Data |

**Guardrail trigger:** Power User sessions per week below 4.8 in the exposed group for two consecutive weeks pauses the rollout. A statistically significant drop is a stop signal.

**Bad signal:** rail views are high, but browse-to-play is flat against the holdout after week 3. That's a message-market mismatch: people see the rail but don't start a film. The action is to swap picks or labels within two weeks, not to stop.

## Decision Rules

- **Week 8 · keep:** browse-to-play at least +4 pts vs holdout at p < 0.05, and the guardrail holds. Continue to the Month 3 read.
- **Week 8 · iterate:** positive but below +4 pts, or not significant. Change picks or labels and re-read.
- **Week 8 · stop:** a significant Power User drop. Pause the rollout and investigate.
- **Month 3 read:** if retention is higher than holdout, the holdout can be released and the rail becomes fully global. If flat, iterate. The holdout stays until this call.

## Open Items

- Name the Support owner for the help article and the brief.
- Name the Legal counsel.
- Editorial to set the rotation cadence and the removal policy.
- Set the Month 3 target from the power calculation.
- Confirm whether the test's holdout cohort has any Month 3 data. The repo doesn't contain a Month 3 holdout readout.
