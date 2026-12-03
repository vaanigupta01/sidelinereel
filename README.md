# SidelineReel: Roster Tagging Confidence Check

Working prototype for the [Ajaia](https://ajaia.ai) Product Manager assessment. I'm the PM for SidelineReel.

**Why this first:** this week's support tickets come from three different clubs and sports, and they all show the same failure. A highlight went to the wrong kid because two jersey numbers on the roster look alike (4/14, 11/1, and swapped digits). A wrong kid in a personal reel breaks the product's core promise, so we stop guessing.

## What the prototype does
- **Coach view → Review queue:** a "Self-resolved by system" counter shows the coach only gets the hard cases. A reminder banner ("N clips need you before Saturday's recap", with reminders sent 24h and 3h before) sits above the flagged clips, each showing with the reason (look-alike number on roster, low confidence, parent report) and a countdown to the weekly recap. Unreviewed clips are left out of the recap, never guessed.
- **Coach view → Clip review:** shows the top-2 candidates. The coach can confirm A, confirm B, pick someone else from the roster (Neither), or choose **Not our player / not a highlight**. That last one archives the clip into no kid's reel, and the coach can restore it from the Archived section. Each decision updates the queue and the chosen kid's reel.
- **Parent view → Reel:** the reel cover only comes from confirmed or high-confidence clips. **Not my kid** pulls a clip from the reel immediately and sends it to the coach's queue.

Matching rules: auto-include a clip at ≥ 90% confidence, or ≥ 97% when the kid's number has a look-alike on the roster. Anything below 80% always goes to review.

## Run it
Open `index.html` in any browser. It's a single file with no build step and no backend. State lives in memory, and **Reset demo** restores the sample data.
