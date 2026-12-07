# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** **A1 · Spotlight Curated Rail.** A hand-picked homepage rail that bypasses the algorithm.
- **My finalized Must-Haves (after overriding the AI):**
  - **M1:** The Spotlight rail appears on the homepage in the first screen, above the algorithmic rows. *Why it is a Must:* A Wanderer who has to scroll past the 15,000-title rows never sees it, so nothing changes.
  - **M2:** The rail holds a small hand-picked set of 8 to 12 titles, the same for every exposed viewer, not chosen by the algorithm. *Why it is a Must:* A small trusted set is what removes the overload. Without it, the rail is just another row.
  - **M3:** Each card shows the poster and title. *Why it is a Must:* Without them a viewer can't recognise a film and choose.
  - **M4:** Tapping a card opens a title view with a Play button, so a film starts within 2 taps of the rail. *Why it is a Must:* This is the browse-to-play step in the 41% to 45% target.
  - **M5:** Only titles playable right now are shown. *Why it is a Must:* A dead card means a failed play and lost trust, which undoes the point of curation.
- **What I demoted from Must → Should/Won't, and why:** Nothing. The Must-Haves held up as written.
- **One thing my PRD makes explicit that a vague brief would have missed:** The PRD called out what is Now, Next and Later, which a brief would not have touched. It also covered the exact screens to build and their behavior.
- **Where the prototype revealed a gap in my PRD logic (what I updated):** The prototype looked good, with a few minor UI mismatches that I flagged in the PRD:
  - All tiles should be the same size.
  - Year, duration and category of each movie should follow one specific format and look the same for every movie, instead of breaking down for some.
  - The horizontal scrollbar should not show. Instead, the last visible movie should be half visible, so it is clear there is more to scroll.
- **My shareable prototype URL:** [`04-roadmap/prototype.html`](prototype.html)
