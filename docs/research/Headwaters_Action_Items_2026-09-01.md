# Headwaters Project — Action Items
**As of September 1, 2026. Ranked by leverage-to-effort, hard deadlines first.**

---

## 0. Hard-deadline items (do these regardless of anything else below)

1. **Xcel gas rate case comment — Proceeding No. 25AL-0538G.** Decision expected Q4 2026; comment window is functionally open until then. This is the highest-leverage near-term item: Staff and the Utility Consumer Advocate already put independent numbers on the record (net $15M decrease / ~$85–86M increase) well below the $122.7M settlement — a comment citing those two filings by name is citing the Commission's own experts against the settlement, not just public sentiment.
   - Online form: puc.colorado.gov/comments
   - Email: dora_puc_comments@state.co.us
   - Phone (oral comment, English/Spanish): (303) 869-3490
   - Mail: Colorado Public Utilities Commission, 1560 Broadway, Suite 250, Denver, CO 80202
   - **Reference Proceeding No. 25AL-0538G in every submission.**
   - Angle: tie to the 22.2%-since-2023 electric rate history (PUC's own staff figure) as evidence of a pattern, not an isolated ask.

2. **Verify Boulder franchise opt-out status.** Confirm whether the April 2025 citizen petition reached the Nov 2025 ballot and what happened. Confirm whether council or a citizen petition intends to use the 2026 "any reason" opt-out window before it closes. This determines whether Boulder energy-democracy work this year is offense (push an opt-out effort) or defense (respond to Xcel's counter-messaging). Source: Boulder Reporting Lab archive, Boulder County Clerk election records, City of Boulder council agendas since Jan 2026.

---

## 1. Public comment pipeline

Build this as a standing capability, not a one-off. Same infrastructure should serve Xcel gas case, any future Colorado River comment cycles, and municipal water-restriction hearings.

- **Template + one-click structure:** short form letter (under 200 words) usable by anyone in the organizing network, plus a "why this matters" one-pager per proceeding, so participation doesn't require reading the underlying filing.
- **Deadline tracker:** single page on the platform (or a synced doc) listing every open comment period with proceeding number, deadline, and submission method. Currently: 25AL-0538G (Q4 2026 decision). Add Colorado River items as the next two-year cycle (2029–2030 guidelines) opens for input — likely not until 2027–2028, but the tribal consultation structure created by the ROD may generate earlier engagement points; monitor.
- **Rehearing option:** electric case (25AL-0494E) is decided but parties retain rehearing/reconsideration rights on the written order once issued — confirm whether public comment (not just formal party status) has any role at that stage; if not, note it as a dead end so no effort is wasted there.
- **Boulder-specific:** if the 2026 opt-out window is live, PUC comment infrastructure doesn't apply — this is a city council / ballot-petition process. Separate pipeline: council public comment sign-up, petition signature-gathering support if a citizen measure is active.

---

## 2. Website development (GitHub Pages)

Deferred pending desktop access — this is the unblock list for that session.

1. **Repo + Pages setup.** Create repo, enable GitHub Pages from `main` branch (or `/docs` folder), confirm custom domain if you're pointing one at it — decide before generating internal links so you're not rewriting them later.
2. **Four-stream information architecture**, matching your existing content plan:
   - Structural explainers (long-form, the "how systems actually function" pieces)
   - Live crisis dashboard (needs a data-refresh plan — see below)
   - Organizer library (comment templates, one-pagers, contact lists — the stuff built in section 1)
   - Political pressure campaigns (current: Xcel gas case, Boulder franchise; add as they open)
3. **Dashboard data sources to wire up now, since you have live values as of this briefing:**
   - Lake Powell/Mead elevation — lakepowell.water-data.com and reservoirs.earth both publish daily figures; either is scriptable for a simple fetch-and-display widget, or manual weekly update if you want to avoid build complexity early.
   - Denver Water reservoir % and drought stage — denverwater.org/tap publishes a weekly Water Watch Report through the summer.
   - PUC proceeding status — puc.colorado.gov e-filings has a per-proceeding page; link directly rather than mirroring content, to avoid staleness.
   - Decide now: static site rebuilt periodically vs. live client-side fetch. Given no backend, periodic manual/scripted rebuild is the lower-effort choice for a first launch.
4. **Rollout order stays as previously set:** organizing formations first, public launch timed to drought/rate-case escalation. Given the Aug 26 Denver Water lawn-watering escalation and the Q4 gas case decision, **a public launch window in Q4 2026 lines up with two live news pegs simultaneously** — worth targeting instead of an arbitrary date.

---

## 3. Writing pipeline

Concrete piece ideas, mapped to the four streams, using material already gathered in this briefing.

### Structural explainers
- "Colorado won the water fight and lost the water" — the three-axes argument from the briefing (compact vs. utility vs. local supply), written for a general audience without the axis-1/2/3 scaffolding showing.
- "What a $157 million rate cut still costs you" — walk through the electric case's settlement-to-decision arc (9.9% ask → 6.3% settlement → 4.4% final) as a case study in how monopoly rate regulation absorbs public pressure without eliminating the underlying extraction.
- Update the existing Glen Canyon/Roberts Tunnel vulnerability pieces with the new elevation numbers (Powell at 3,517.87 ft, ~28 ft above minimum power pool) — the margin has compressed since your last draft; don't publish the old figures.

### Live crisis dashboard
- Already scoped in section 2. Content need: short explainer text for each metric (why Lake Mead's elevation matters, what "Stage 1 drought" actually restricts) so the dashboard isn't numbers without context.

### Organizer library
- One-pager: "How to comment on the Xcel gas case" (deadline, proceeding number, template, why it matters) — highest immediate utility, ship this first.
- One-pager: "Boulder's 2026 opt-out window" once status is verified per section 0.
- Contact sheet: PUC comment channels, Boulder council members, Denver Water board contacts.

### Political pressure campaigns
- Current live targets: Xcel gas case (comment deadline), Boulder franchise (pending verification).
- Held for next cycle: Colorado River 2029–2030 guidelines input, once that process opens.
- Federal: Nevada's Aug 24, 2026 lawsuit against the ROD is worth a watching brief piece even though it's not a Colorado action directly — the outcome affects whether future two-year cycles could impose Upper Basin obligations, which is Colorado's actual future exposure on this axis.

---

## 4. Organizing formation integration

- Route the Xcel gas case one-pager to Denver DSA and the Boulder energy-democracy contacts directly, ahead of any public platform launch — matches your existing "formations first" sequencing.
- Flag the three-axes framing (section 5 of the briefing) for any joint messaging with Boulder muni/energy-democracy organizers, so water-compact good news doesn't get used by opponents to argue Xcel accountability work is less urgent.

---

## 5. Research gaps to close before next update

- Boulder franchise opt-out status (section 0.2) — highest priority, blocks a whole content stream.
- Whether the electric case's written CPUC order (post-verbal-ruling) changes any of the $157M/4.4% figures — verbal rulings can shift before the written decision issues.
- Tribal consultation structure mechanics under the ROD — worth a direct read of the ROD's consultation-structure language before writing anything that characterizes it as adequate or inadequate.
