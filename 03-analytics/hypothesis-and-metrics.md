# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on Spotlight-exposed Wanderers churning 22 points less than non-exposed Wanderers, I believe that removing decision paralysis with curated Spotlight picks for Wanderers and Casual Browsers will result in more of them finding and starting a film, and lower churn, as measured by a 10% relative increase in browse-to-play conversion (about 41% to 45%). I will protect Power User weekly sessions (4.8×) and will make a go/no-go decision after 8 weeks of exposure against a holdout group.

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| Month 3 retention (Spotlight-exposed vs. holdout) | North-star | Higher than holdout at Month 3; checked before any full-scale rollout | Retention fades after the first-week lift (about 50% lost by Month 3), so this shows whether Spotlight's effect lasts and churn is falling |
| Browse-to-play conversion (Casual Browsers & Wanderers) | Leading indicator | +10% relative (about 41% → 45%) | Shows the gap is closing: more browsers find a film worth starting instead of leaving to decide elsewhere |
| Power Users' sessions per week | Guardrail | Must not drop below the current 4.8× | Protects the existing high-value base while we improve discovery for everyone else |

## Pre-work · Hypothesis check

- **Role (from M2):** A Wanderer or Casual Browser who opens StreamLine without a title in mind and wants to be guided to something worth watching. Power Users are protected as a guardrail, not targeted.
- **Goal:** Find one great film worth tonight's viewing, quickly, without leaving StreamLine.
- **Friction / moment of misery:** They open the app and face 15,000 titles with weak discovery tools, so they freeze (quantity over quality, decision paralysis) and leave the platform to decide what to watch.
- **Current workaround (M2):** Google (for recommendations), their own personal watchlists, friends (asking what to watch), and competitor / curated rival services.
- **Problem Hook (M1):** We must solve the engagement plateau and rising churn caused by Wanderers and Casual Browsers who freeze in a 15,000-title warehouse, can't find a film worth starting, and leave to decide elsewhere, including to curated rivals, while protecting the engagement of our most loyal Power Users.
- **Value Proposition (M1):** For Wanderers and Casual Browsers who open StreamLine wanting a great film tonight but freeze in a 15,000-title warehouse, we will give them Spotlight, a trusted, human-curated space of great cinema inside StreamLine, because engagement has plateaued, churn is rising, and curated rivals are earning viewers' trust every month we wait.

## Reading the data snapshots

- **Funnel vs. the M2 friction point:** The funnel confirms it. Almost 30% of visitors are lost on the homepage itself, never selecting a title, which suggests they never found anything worth exploring. Of those who do start browsing, only 48% reach the details page, so more than 50% never reach a title they are interested in. The numbers dip further at start-playing and the 30+ minute watch mark. Daily active users are declining on mobile, and the launch of Spotlight did not increase active users or average session length. The lift we see with Spotlight may apply only to the users who are left; the drop-offs were even worse before it.
- **Retention vs. the workaround:** Spotlight appears to be working. Retention rose about 10–15% in the first week, but the effect does not last: it stays above the pre-Spotlight average, yet by Month 3 (December) we still lost 50%. The snapshot looks encouraging overall, with room to do better.
- **LTV gap and content mix (61% trending for Wanderers):** This supports the theory. Spotlight is helping Wanderers, who look for trending content, find titles and has performed exceptionally well for them. It is less useful for Power Users, who already know what they want to watch. New features should make the tool better for everyone without affecting Power Users.

## Hypothesis build

- **Qualitative evidence (M2):** They open the app, face a 15,000-title catalog with weak discovery tools, and freeze. The research describes this as a catalog that "produces overload instead of satisfaction".
- **Quantitative evidence (M3):** In Engagement & Funnel Health (last 90 days), about 50% of users drop out of the funnel between opening the app and finding a title worth watching.
- **Persona:** The Wanderer / Casual Browser.
  - *Role:* A subscriber who opens StreamLine without a title in mind and wants to be guided to something worth watching.
  - *Goal:* Find one great film worth tonight's viewing, quickly, without leaving StreamLine.
  - *Friction:* Decision paralysis. With nothing signalling which films are worth their time, they can't choose and leave the platform to decide.
- **Problem we are solving:** Wanderers and Casual Browsers freeze in decision paralysis when browsing StreamLine's 15,000-title catalog, because nothing tells them which films are worth watching, so they leave to decide elsewhere.
- **Strategic outcome:** Wanderers and Casual Browsers will start and finish a film inside StreamLine by choosing from Spotlight's curated picks, instead of leaving to Google, ask friends or open a curated rival. That should lift engagement among them, reduce churn, and protect subscription revenue.

### Mapping to business metrics

- **Retention:** Viewers who reliably find something great keep using the service, which addresses the engagement plateau.
- **Churn:** Lapsed users cite catalog overload as a reason for leaving, so removing the paralysis targets that cause of cancellations. Fewer defections to curated rivals follow.
- **Revenue:** Keeping loyal, high-value subscribers protects recurring revenue. A premium Spotlight tier could add upside, but nothing in the research supports that yet.

### Metrics and decision window

- **Primary success metric (initiative signal):** Browse-to-play conversion for Casual Browsers and Wanderers, meaning the share of users who browse titles and then start playing one.
- **Guardrail metric (product signal):** Power Users' sessions per week, currently 4.8×, which must not drop.
- **Decision window:** 8 weeks of exposure against a holdout, then a go / pivot / kill call. Also a Month 3 retention check before any full-scale rollout.
