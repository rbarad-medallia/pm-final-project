# Launch Segments · A1 Spotlight Curated Rail

**Owners:** Data defines and validates the rules. Marketing owns the holdout list and the email segment. Engineering builds the assignment.

**Status:** Proposed. Thresholds marked *(proposal)* come from this repo's persona and metric definitions, not from measured data. Data confirms or changes them against the last 90 days before launch.

## Two populations, kept separate

| Population | Who | Rule |
|---|---|---|
| **Rail** (A1) | Every active subscriber on Home, except the holdout | Not segment-targeted. Global release. |
| **Email** | Wanderer / Casual Browser segment only, minus holdout and Power Users | Targeted. One launch send. |

The rail is global. Only the email is targeted. Don't describe the rail as a targeted feature.

## Definitions

**Window and freeze.** Classify on the 28 days before launch, and freeze membership on launch day. Classification uses pre-launch behaviour only. Never classify on browse-to-play or any other outcome metric, because that would select people on the result.

1. **Active subscriber.** Paid subscription active on launch day, with at least one session in the window. Excludes paused, cancelled, and lapsed accounts.

2. **Power User.** Average sessions per week in the window at or above 4.8 *(proposal; the 4.8 comes from the guardrail metric)*. Data must confirm that 4.8 is the Power User group's own average and not the whole base's. If it's the whole base's, the guardrail threshold and this definition disagree.

3. **Wanderer / Casual Browser.** Active subscriber, not a Power User, where at least 50% of window sessions start on Home without a search query or an open title page *(proposal; this operationalises "opens without a title in mind" from M2)*.

4. **Unclassified.** Active subscribers who match neither rule, and subscribers who joined inside the window. They get the rail but are not in the email and are not in the holdout.

## Holdout

- **Who is in it:** a random 5–10% of the Wanderer / Casual Browser group, plus a random 5% of Power Users. The Power User slice is what lets the guardrail be read against a control.
- **Size check:** indicatively, about 4,400 Wanderers and Casual Browsers per arm detects a +3 pt lift on a 50% base (80% power, 5% two-sided). Data confirms the real segment count before the holdout percentage is set.
- **Assignment:** hash of the account ID with a launch-specific salt. Written once at launch and never reassigned. Stored in a table that Marketing and Data can both read.
- **Exclusions:** the holdout is excluded from the launch email, all CRM and push sends, and any targeted in-app messages. Organic social is public and can't be excluded. Document that leak in the readout.

## Email list

Active subscribers who are:
- classified Wanderer / Casual Browser,
- not in the holdout,
- opted in to marketing email,
- not on an existing suppression list.

One send at launch. No follow-up send until the 8-week read.

## Data validation before launch

- Segment sizes and their share of the base: Wanderer / Casual Browser, Power User, unclassified, holdout.
- Confirm that 4.8 is the Power User group's own average.
- Check that the Wanderer / Casual Browser group reproduces the M3 "61% trending" content share. If it doesn't, the rule isn't capturing the persona.
- Re-run the holdout assignment and confirm it's stable.
- Test-send to a holdout account and confirm it's excluded from the email.

## Open items

- The 50% Home-start threshold is a proposal. Data may set it differently once it sees the distribution.
- The Power User cut-off may need to move if the 4.8 average turns out not to match the group.
