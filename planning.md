# TakeMeter – Planning Document
**Community:** r/nba  
**Project:** AI201 Project 3  

---

## 1. Community

I chose **r/nba** (NBA subreddit, ~8M members) because it produces a constant, high-volume stream of text-based discourse that varies dramatically in quality. After a big game, the sub is flooded with emotional one-liners; on slow news days, it hosts long analytical threads breaking down play styles, historical comparisons, and statistics. This variance makes it an ideal classification target — the same community, same topic, wildly different discourse quality.

r/nba is a good fit for this task because: (a) regular members actively distinguish "hot takes" from "actual analysis" in their replies, meaning these categories are community-recognized, not externally imposed; (b) the text is almost entirely English and public; (c) there are enough posts across all label types to hit 200 examples without scraping edge cases.

---

## 2. Label Taxonomy

### `analysis`
**Definition:** The post makes a structured argument using specific, verifiable evidence — statistics, historical comparisons, tactical observations, or sourced claims — and uses that evidence to support a conclusion.

**Example 1:**  
> "Jokic is averaging 14.2 assists per game in the playoffs over the last 3 years, which is higher than Magic Johnson's best playoff assist average. His passing from the center position fundamentally changes what offensive schemes are viable."

**Example 2:**  
> "The Celtics' defensive rating drops from 108 to 116 in the 4th quarter this season. That's not fatigue — their 4th-quarter rotation shortens to 7 players, and their bench unit has a -9 net rating in closing minutes. The coaching decision, not the players, is the issue."

---

### `hot_take`
**Definition:** A bold, confident opinion stated without meaningful supporting evidence. The post asserts a position — often provocative or polarizing — but relies on framing and conviction rather than reasoning.

**Example 1:**  
> "LeBron is not a top-3 player of all time. Jordan, Kareem, and Magic all have better cases. LeBron's rings are watered-down and everyone knows it."

**Example 2:**  
> "Stephen Curry ruined basketball. The three-point era made the game less physical, less interesting, and rewarded lazy shot selection. Dominant big men were more entertaining."

---

### `reaction`
**Definition:** An immediate emotional response to a specific, recent event (a game, a trade, a play, breaking news). Little to no argument — the post is expressing a feeling in the moment, not making a broader claim.

**Example 1:**  
> "WHAT DID I JUST WATCH. That Ja Morant dunk in OT is the most insane thing I've seen all season. This man is not human."

**Example 2:**  
> "Can't believe they traded KD. Season is over. I'm done. Done done done."

---

## 3. Hard Edge Cases

**Anticipated hard case: stat-supported opinion**

> "LeBron's usage rate in clutch situations this postseason is 34% — that's why the Lakers lose close games."

This cites a specific statistic (→ `analysis`) but uses it as ammunition for a hot opinion rather than as part of a reasoned argument (→ `hot_take`).

**Decision rule:** If the post provides **at least 2 pieces of specific, verifiable evidence** AND uses them to build toward a conclusion, label `analysis`. A single stat deployed to validate a strong opinion without further reasoning = `hot_take`. Evidence must be load-bearing, not decorative.

**Second anticipated hard case: emotional reaction with opinion**

> "Refs completely stole this game. That last foul call was inexcusable. The NBA needs to fix officiating."

This starts as a reaction (emotional, event-specific) but ends with a broader claim. **Decision rule:** If the post's *dominant content* is immediate emotion tied to a specific event, label `reaction`. The presence of a trailing opinion doesn't elevate it to `hot_take` unless the opinion is the main point.

---

## 4. Data Collection Plan

**Source:** Reddit — r/nba public posts and comments, collected manually by browsing hot/top/new feeds across different time periods (during season, playoffs, off-season news cycles).

**Target distribution:**
- `analysis`: ~70 examples (35%)
- `hot_take`: ~80 examples (40%)
- `reaction`: ~60 examples (30%)

**Why this split:** Hot takes are the most common type of post on the sub; analysis is rarer but well-represented; reaction posts spike around game nights.

**If a label is underrepresented after 200 examples:** Search specifically for posts that fit that label type — for `analysis`, search threads tagged [Film Study] or long comment chains; for `reaction`, look at game threads from specific recent games.

**Collection method:** Manual copy-paste into a CSV with columns: `text`, `label`, `notes`. I will collect 30–40 examples first to verify my labels apply cleanly before committing to full annotation.

---

## 5. Evaluation Metrics

**Primary metric:** Per-class F1 score for each of the 3 labels.

**Why not accuracy alone:** My dataset has mild class imbalance (~40% hot_take). If the model predicted `hot_take` for every input, it would achieve ~40% accuracy — which looks acceptable but is completely useless. F1 penalizes both over-prediction (low precision) and under-prediction (low recall), making it a better measure of real learning.

**Additional metrics:**
- Confusion matrix: to identify which label pairs are being confused and in which direction
- Per-class precision and recall: to distinguish whether errors are false positives or false negatives for each class

**For the baseline comparison:** I will also report overall accuracy for both models to make comparison straightforward, but per-class F1 is the primary signal.

---

## 6. Definition of Success

**Minimum acceptable:** Fine-tuned model achieves per-class F1 ≥ 0.65 for all 3 labels on the test set, and meaningfully outperforms the zero-shot baseline (by ≥ 5 percentage points overall accuracy).

**Good enough for deployment:** Per-class F1 ≥ 0.70 for all labels. At this threshold, the classifier would be useful as a triage tool — surfacing likely `analysis` posts for community highlighting, or flagging `hot_take` posts for context warnings — with acceptable error rates.

**Red flags that would disqualify deployment:** Any single label with F1 < 0.50 (the model has failed to learn that distinction), or fine-tuned accuracy below the baseline (fine-tuning made things worse).

---

## 7. AI Tool Plan

### Label stress-testing
I will give Claude my label definitions and the two edge cases above, and ask it to generate 10 posts that sit at the boundary between `analysis` and `hot_take`. If any of those posts are genuinely unclassifiable under my rules, I'll revise the decision rule before annotating 200 examples.

### Annotation assistance
I will use an LLM (Claude or Groq) to pre-label batches of 20–30 examples at a time by providing my full label definitions and asking it to assign exactly one label per post. I will then review and correct every pre-assigned label myself before accepting it into the dataset. Pre-labeled examples will be noted in a `notes` column as `"pre-labeled, reviewed"`.

### Failure analysis
After fine-tuning, I will paste my list of misclassified examples into Claude and ask it to identify common patterns (e.g., "are these all short posts?", "do they all involve a specific player?", "are they all sarcastic?"). I will then verify each identified pattern by re-reading the examples myself before including it in my evaluation report.

---

## Stretch Features (if time permits)
- [ ] Deployed interface (Gradio or simple HTML form with Groq API)
- [ ] Error pattern analysis
- [ ] Confidence calibration

*This document will be updated before starting any stretch features.*
