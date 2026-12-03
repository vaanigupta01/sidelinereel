# SidelineReel: What We Build Next
**Vaani** · Product Manager assessment for [Ajaia](https://ajaia.ai)

- **Video:** [Watch the walkthrough](https://drive.google.com/file/d/1nnoagPAoPJaQm1LPgWNJf9U0q2XGXNTg/view?usp=sharing)
- **Prototype:** [Open the live prototype](https://vaanigupta01.github.io/sidelinereel/)
- **Resume:** [View resume](https://drive.google.com/file/d/1gfF4LHM6LbfBHyPb2QUVbxKDF5Giq99R/view)
- **Portfolio:** [vaanigupta.is-a.dev](https://vaanigupta.is-a.dev/)

---

## Task 1. The roadmap call

### What the signal actually says

| # | Signal | What it says | Strength of evidence | Who is pushing |
|---|---|---|---|---|
| 1 | Carla (Ridgeline) email | Wants livestreaming before signups in 6 weeks. Also says highlight reels drove half her parents' renewals. | One client's board request. No usage data. | Biggest club account |
| 2 | Survey vs usage | 58% of parents ask for more editing controls. Only 6% opened the Reel Editor, and under 1% of those finished an edit. Share on the auto-recap is used in 90% of recaps. | Mixed. Low editor use may mean parents don't need editing. It may also mean parents tried it, found the controls missing, and stopped opening it. Share use is strong evidence that the zero-effort recap is the core value. | Research lead |
| 3 | Support tickets | 3 of 5 tickets are the wrong kid in a reel, from 3 different clubs (Ridgeline, Brightwater, Cobblestone). Each involves a visually similar number: 14/4, swapped digits, 1/11. The other two are an app icon request and a missing watermark. | A repeated pattern across clubs and sports, same root cause. | Parents and coaches |
| 4 | Sales Slack | $180k renewal at risk. Sales wants a concrete commitment on livestreaming. | Commercial pressure, no product evidence. | VP Sales, Sales Ops |
| 5 | Product health | "92% Reel Share Rate" is measured only over reels that were opened. About 30% of generated reels are never opened, mostly because notifications arrive late at night or the thumbnail shows the wrong kid. | Strong. The analytics team names the causes. | Analytics |

**What ties it together:** the product's core job is getting the right kid's highlights to their family, with no effort from the family. Usage proves parents value that job (90% share on auto-recaps). The biggest threat to it is roster tagging. It puts the wrong kid in the reel and on the thumbnail, which hurts trust and leaves reels unopened. That's showing up in tickets from three clubs, including Ridgeline.

**The real share rate:** 92% of opened reels × 70% of reels that get opened ≈ **64% of generated reels shared**. The headline figure hides about a third of the product's output.

### Ranked roadmap

| Rank | Item | Why now | Evidence |
|---|---|---|---|
| **1** | **Roster tagging confidence check for look-alike jersey numbers.** The system resolves what it can, and a coach confirms only the clips it can't. | It protects the core job. It fixes wrong-kid reels and thumbnails, one of the two named causes of the ~30% unopened reels. It also directly affects Ridgeline. | 3 of 5 tickets from 3 clubs, analytics note, Carla's own words about reels driving renewals |
| 2 | Send reel notifications at a sensible local time (e.g. morning, or the parent's chosen time) | Cheap fix for the other named cause of unopened reels. Ships right after item 1. | Analytics note |
| 3 | Fix the metric: report share rate over **generated** reels, and add "wrong-kid reports per 1,000 reels" | We can't steer on a number that hides 30% of output | Analytics note |
| 4 | Watermark missing on camera-roll save | Real bug, low impact, the coach says it isn't urgent | 1 ticket |

### What I would NOT build next, and why

- **Livestreaming for Ridgeline: not on the next roadmap.** It's a different product: real-time video infrastructure, camera reliability, bandwidth, and streaming minors publicly to strangers, which brings safeguarding and consent questions for youth sports. It comes from one account's board, and no other evidence in the materials supports it. Carla herself credits the *reels* for half her renewals.
  - **What I'd tell Carla and Sales, concretely:**
    1. Your own parents are hitting the wrong-kid problem, and we're shipping the fix before signups open, with a before/after accuracy report for Ridgeline.
    2. Livestreaming is in discovery, not development. We'll interview Ridgeline's board and scouts about the use case, and give a yes/no decision with a date in writing within 4 weeks.
    3. Until then, we'll make it easy to link the club's existing stream (from whatever tool they use) next to the team recap.

    That gives Sales concrete dates without promising a product we haven't validated.
- **More Reel Editor controls: not next, but not ruled out.** The 58% ask is real. Low editor use may partly be because parents already know the controls they want are missing. But some of the editing demand is likely parents fixing reels that show the wrong kid, so we fix that first. After item 1 ships, we look at editor usage and re-ask the survey question. If the demand holds, the editor moves up, and its release is announced to parents.
- **New app icon: not now.** One request, cosmetic. Backlog.

---

## Task 2. Spec: Roster tagging confidence check

### Outcome
Every clip in a kid's reel, and every reel thumbnail, shows the right kid. When the system isn't sure, it tries to resolve the clip itself first. If it still can't, a coach decides. The system never guesses.

**Success metrics** (baseline them in week 1; the targets are starting points):
- Wrong-kid reports per 1,000 reels: **down 80% within 3 weeks** of launch.
- Share of generated reels never opened: **from ~30% to under 15%**, once roadmap item 2 (notification timing) also ships.
- Share rate over generated reels (the corrected metric): up from ~64%.

**Guardrails:**
- Coach load: **5 or fewer flagged clips per team per week**, at most about 2 minutes of review.
- Timeliness: **90% or more of flagged clips reviewed before the recap sends.**

### Users
- **Coach:** confirms the few clips the system can't resolve.
- **Parent:** receives accurate reels, and can report "Not my kid".

### In scope (roadmap item 1)
1. **Look-alike detection.** When a team's roster is loaded, mark the jersey pairs that are easy to confuse: one number contains the other (1/11, 4/14), digits are swapped (12/21), or common visual pairs (6/8, 3/8). The list is configurable.
2. **Self-resolve before flagging.** For an uncertain clip, the system first checks other frames of the same player in that game, where the number may be fully visible, plus that game's attendance list. If that settles it, the clip goes to the reel with no human step.
3. **Confidence flag.** A clip still unresolved is flagged when (a) tag confidence is below a threshold (default 0.85, configurable), or (b) the number belongs to a look-alike pair on that roster.
4. **Hold.** Flagged clips are held out of reels, recaps and thumbnails until a coach confirms them.
5. **Coach review queue (mobile).** Each flagged clip shows the clip, the reason it was flagged, the 2 most likely players from the roster, and four actions:
   - **Confirm [Player A]**
   - **Confirm [Player B]**
   - **Someone else** (pick from roster)
   - **Not our player / not a highlight.** For an opponent or a non-play: the clip is archived and goes into no kid's reel. It is never deleted.
6. **Reminders before the deadline.** If flagged clips are waiting, the coach gets an in-app message and a push notification 24 hours and 3 hours before the weekly recap sends ("3 clips need you before Saturday's recap").
7. **Deadline rule.** Clips still unreviewed when the recap sends are left out of that recap, never auto-assigned. They stay in the queue and join the next reel once confirmed. The coach sees a summary of what was held back.
8. **Thumbnails** only use clips that are high-confidence, self-resolved or confirmed by a coach.
9. **Parent "Not my kid" button** on each clip. It removes the clip from that kid's reel right away and sends it to the coach queue.
10. **Logging** for every flag, self-resolve, decision, reminder, deadline hold and parent report, by club and team. This feeds the metrics and the model team.

### Not in this build
- **Tagging model improvements:** these run **in parallel** from day one. The model team uses this feature's logs, where every coach decision is a labelled example, so over time the coach queue shrinks.
- **Notification timing:** next, as roadmap item 2, right after this ships.
- **Face recognition of children:** not proposed, because of privacy and consent for minors.
- **Livestreaming and Reel Editor changes:** see Task 1.

### Where a human stays in the loop
- The **system** resolves everything it can first.
- The **coach** decides every clip the system can't resolve. The system never picks between look-alike numbers on its own.
- A **parent report** removes the clip from their child's reel immediately, but **only a coach** can reassign it.
- Thresholds and the look-alike list are tuned by the product team from the logs, not adjusted automatically.

### Acceptance criteria
1. Given a roster with #4 and #14, when a clip is tagged #4 with confidence 0.95 and self-resolve cannot confirm it, it is flagged with reason "Look-alike number on roster (4/14)".
2. Given a roster with #4 but no #14, when a clip is tagged #4 with confidence 0.95, it is not flagged and goes straight to the reel.
3. When self-resolve finds another frame in the same game where the number is clearly read, the clip is assigned without a flag and logged as "self-resolved".
4. Any unresolved clip with confidence below 0.85 is flagged with reason "Low confidence".
5. A flagged clip never appears in any reel, recap or thumbnail before a coach confirms it.
6. When the coach taps Confirm [Player B], the clip goes to Player B's reel only, and the queue count drops by 1.
7. When the coach picks Someone else → Player C, the clip goes to Player C's reel.
8. When the coach taps Not our player / not a highlight, the clip goes into no reel, is archived (not deleted), and can be restored by the coach.
9. With flagged clips pending, the coach receives the in-app message and push notification 24 hours and 3 hours before the recap send.
10. A clip still unreviewed at send time is left out of that recap, stays in the queue, appears in the coach's held-back summary, and is logged as "deadline hold".
11. When a parent taps Not my kid, the clip disappears from that child's reel within 1 minute and appears in the coach queue with reason "Parent report".
12. A reel thumbnail is never taken from a flagged, unconfirmed clip.

### Top two ways this fails, and what catches it
1. **Coaches don't review the queue.** Clips keep getting held back, and parents see fewer highlights.
   - *Catches it:* per-team dashboard of flags per week, review time and deadline holds. Alert if a team goes over 5 flags a week or under 90% reviewed on time.
   - *Response:* tune the threshold, improve self-resolve, let an assistant coach review.
2. **The model is confidently wrong.** A high-confidence tag on a number with no look-alike on the roster is still the wrong kid, so it skips the check.
   - *Catches it:* "Not my kid" reports per 1,000 reels by club and sport, plus a weekly audit of 50 randomly sampled unflagged clips.
   - *Response:* if reports don't fall as expected, lower the threshold or add look-alike pairs, and pass the cases to the model team.

---

## Task 3. Prototype

**Link:** [vaanigupta01.github.io/sidelinereel](https://vaanigupta01.github.io/sidelinereel/)

Both sides of the loop, inside the SidelineReel app, with a role switcher:
1. **Coach: review queue.** Flagged clips with their reasons and a reminder of the time left before the recap.
2. **Coach: clip review.** The top 2 candidate players, plus Someone else and Not our player / not a highlight. The decision updates the reels.
3. **Parent: my kids' reels.** The parent's own registered kids are shown by default, with a toggle if there are two and an option to view another kid's reel. "Not my kid" on each clip sends it back to the coach queue.

---

## Task 4. AI workflow note

- **Used AI for:** Claude to tabulate all five materials, check the survey against usage, check the share-rate maths (92% × 70% ≈ 64%), and draft the spec structure and acceptance criteria. Claude Code to build and deploy the prototype.
- **Kept human:** the ranking, the decision not to build livestreaming, what we tell Carla and Sales, the human-in-the-loop rules, and these product calls on Claude's draft:
  - I softened "don't build editor controls" to "re-test after the fix", because low editor use may mean the controls parents want are missing.
  - I added coach reminders before the deadline, so clips aren't left out without warning.
  - I made model improvement run in parallel rather than "later".
- **What AI got wrong:** Claude Code put long blocks of plain text straight onto the screens, which is hard to read. I had it restructure them into cards and collapsible sections for detail that isn't needed day to day. It also made the parent pick their kid from the whole team. I changed it so the parent's own registered kids show by default, with a toggle for two kids and an option to view another kid's reel.

---

*Reference: [ajaia.ai](https://ajaia.ai)*
