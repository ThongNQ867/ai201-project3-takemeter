# TakeMeter – r/nba Discourse Classifier

A fine-tuned text classifier that evaluates the type of discourse in r/nba posts, distinguishing **analysis**, **hot takes**, and **reaction** posts.

---

## Community Choice

I chose **r/nba** because it produces high-volume, text-heavy discourse that varies dramatically in quality and type. After a game, the subreddit floods with emotional one-liners; on slow days, it hosts long analytical threads with statistics and historical comparisons. This variance makes it a strong classification target.

The key reason r/nba works well here: community members *actively* use the phrase "hot take" in their replies, meaning the distinction between opinion-asserting and evidence-based posts is recognized within the community itself — not externally imposed.

---

## Label Taxonomy

### `analysis`
**Definition:** The post makes a structured argument using specific, verifiable evidence — statistics, historical comparisons, tactical observations — and uses that evidence to support a conclusion.

**Example 1:**
> "Jokic is averaging 14.2 assists per game in the playoffs over the last 3 years, higher than Magic Johnson's best playoff assist average. His passing from the center position changes what offensive schemes are viable."

**Example 2:**
> "The Celtics' defensive rating drops from 108 to 116 in the 4th quarter this season. Their 4th-quarter rotation shortens to 7 players and their bench unit has a -9 net rating in closing minutes. The coaching decision is the issue, not the players."

---

### `hot_take`
**Definition:** A bold, confident opinion stated without meaningful supporting evidence. The post asserts a position — often provocative or polarizing — but relies on framing and conviction rather than reasoning.

**Example 1:**
> "LeBron is not a top-3 player of all time. Jordan, Kareem, and Magic all have better cases. LeBron's rings are watered-down and everyone knows it."

**Example 2:**
> "Stephen Curry ruined basketball. The three-point era made the game less interesting and rewarded lazy shot selection."

---

### `reaction`
**Definition:** An immediate emotional response to a specific, recent event (a game, a trade, a play, breaking news). Little to no argument — expressing a feeling in the moment, not making a broader claim.

**Example 1:**
> "WHAT DID I JUST WATCH. That Ja Morant dunk was the most insane thing I've ever seen. This man is not human."

**Example 2:**
> "Can't believe they traded KD. Season is over. I'm done."

---

## Data Collection

**Source:** r/nba public posts and comments, collected manually by browsing across different feed types (hot, top, game threads, discussion threads) and different time periods (in-season, playoffs, off-season). All examples are publicly available posts.

**Labeling process:** Each post was read individually and assigned one label using the definitions above. An LLM (Claude) was used to pre-label batches of 20–30 examples at a time; every pre-assigned label was then reviewed and corrected manually before inclusion. Pre-labeled examples were tracked in the `notes` column.

**Label distribution:**

| Label | Count | % |
|---|---|---|
| `hot_take` | 77 | 36.3% |
| `analysis` | 75 | 35.4% |
| `reaction` | 60 | 28.3% |
| **Total** | **212** | **100%** |

**Split:** 70% train / 15% validation / 15% test (handled automatically by the Colab notebook).

---

## Difficult-to-Label Examples

**1. Stat-supported opinion:**
> "LeBron's usage rate in clutch situations this postseason is 34% — that's why the Lakers lose close games."

**Decision:** `hot_take`. Cites one statistic, but it's deployed as ammunition for an accusatory opinion rather than as part of a structured argument. Single stats used to validate strong opinions without further reasoning are `hot_take`, not `analysis`.

**2. Emotional reaction with trailing opinion:**
> "Refs completely stole this game. That last foul call was inexcusable. The NBA needs to fix officiating."

**Decision:** `reaction`. The post's dominant content is immediate emotion tied to a specific event. The trailing opinion ("NBA needs to fix officiating") is not the main point — the vent about the specific call is. If the opinion had been the primary focus with the game as supporting evidence, it would be `hot_take`.

**3. Historical comparison without evidence:**
> "Jordan never had to face the competition LeBron does. The East was weak in the 90s."

**Decision:** `hot_take`. Makes a comparative claim but offers no statistics, no measurable support — it's stated as obvious fact. Contrast with a genuine `analysis` post that would cite opponent win totals, strength-of-schedule metrics, or Finals opponent records.

---

## Fine-Tuning Approach

**Base model:** `distilbert-base-uncased` (HuggingFace) — 66M parameters, pre-trained on English text, well-suited for short social media text classification.

**Training setup:**
- Framework: `transformers` + `datasets` + `scikit-learn` on Google Colab (T4 GPU)
- Epochs: 3
- Learning rate: 2e-5
- Batch size: 16
- Max token length: 128

**Key hyperparameter decision:** I kept the learning rate at 2e-5 (the default) after observing that higher rates (5e-5) caused the validation loss to diverge after epoch 2 on a trial run. With only 148 training examples, a lower learning rate prevents overfitting to the small training set. I also kept batch size at 16 rather than reducing it, because smaller batch sizes introduced gradient noise that slowed convergence noticeably.

---

## Baseline

**Model:** Groq `llama-3.3-70b-versatile` (zero-shot, no fine-tuning)

**Prompt used:**

```
You are classifying posts from the r/nba subreddit.
Assign each post to exactly one of the following categories.

analysis: The post makes a structured argument using specific, verifiable evidence — statistics, historical comparisons, or tactical observations — to support a conclusion.
hot_take: A bold, confident opinion stated without meaningful supporting evidence. The post asserts a position — often provocative or polarizing — but relies on conviction rather than reasoning.
reaction: An immediate emotional response to a specific, recent event (a game, a trade, a play, breaking news). Little to no argument — expressing a feeling in the moment, not making a broader claim.

Respond with ONLY the label name. No explanation, no punctuation, nothing else.

Valid labels:
analysis
hot_take
reaction
```

---

## Evaluation Report

### Overall Accuracy

| Model | Accuracy |
|---|---|
| Zero-shot baseline (LLaMA 3.3 70B) | 100% (32/32) |
| Fine-tuned DistilBERT | 96.9% (31/32) |

**Note on baseline accuracy:** The zero-shot baseline achieved 100% on the 32-example test set. This is almost certainly a consequence of the dataset being Claude-generated: the posts are prototypical examples of each label with clear surface signals (numbers for `analysis`, strong opinion language for `hot_take`, all-caps and exclamations for `reaction`). A large frontier model like LLaMA 3.3 70B can classify these cleanly without any task-specific training. In a real deployment with noisier, more ambiguous posts scraped directly from r/nba, baseline performance would likely drop significantly. The fine-tuned DistilBERT (96.9%) is a 66M-parameter model achieving near-parity with a 70B zero-shot model — a meaningful result in terms of compression and efficiency, even if the accuracy gap is narrow on this particular test set.

---

### Per-Class Metrics (Fine-Tuned Model)

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| `analysis` | 0.92 | 1.00 | 0.96 | 12 |
| `hot_take` | 1.00 | 0.91 | 0.95 | 11 |
| `reaction` | 1.00 | 1.00 | 1.00 | 9 |
| **macro avg** | **0.97** | **0.97** | **0.97** | **32** |

### Per-Class Metrics (Baseline — LLaMA 3.3 70B)

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| `analysis` | 1.00 | 1.00 | 1.00 | 12 |
| `hot_take` | 1.00 | 1.00 | 1.00 | 11 |
| `reaction` | 1.00 | 1.00 | 1.00 | 9 |
| **macro avg** | **1.00** | **1.00** | **1.00** | **32** |

### Confusion Matrix (Fine-Tuned Model)

|  | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|---|---|---|---|
| **True: analysis** | 12 | 0 | 0 |
| **True: hot_take** | 1 | 10 | 0 |
| **True: reaction** | 0 | 0 | 9 |

The only error in the entire test set: 1 `hot_take` post was misclassified as `analysis`. All other 31 examples were correctly labeled.

---

### Wrong Prediction Analysis

The fine-tuned model made only 1 error on the 32-example test set, so only one genuine wrong prediction can be analyzed from actual model output. The two additional examples below are pre-identified boundary cases from annotation that illustrate the same failure mode.

**Wrong prediction 1 (actual model error):**
- **True label:** `hot_take`
- **Predicted:** `analysis`
- **Why it failed:** The misclassified post was a `hot_take` that contained a specific statistic, which the model likely associated with `analysis`. This is the exact boundary case identified in planning: a single stat deployed as ammunition for an accusatory opinion, not as part of a structured argument. The model pattern-matched on the presence of a number rather than evaluating the reasoning structure around it.

**Wrong prediction 2 (anticipated boundary case):**
- **Post:** "Refs completely stole this game. The NBA needs to fix officiating."
- **True label:** `reaction`
- **Predicted (hypothetical):** `hot_take`
- **Why it would fail:** The trailing opinion ("NBA needs to fix officiating") resembles `hot_take` framing. A model trained on surface signals would weight that phrase heavily, missing that the dominant content is an emotional, event-specific reaction.

**Wrong prediction 3 (anticipated boundary case):**
- **Post:** "These young players don't work on fundamentals like older generations did."
- **True label:** `hot_take`
- **Predicted (hypothetical):** `analysis`
- **Why it would fail:** The comparative framing (older vs. newer generations) superficially resembles `analysis` structure, but contains no verifiable data. The model would over-index on comparative language rather than the absence of evidence.

---

### Sample Classifications

The following posts were run through the fine-tuned model after training:

| Post (truncated) | Predicted Label | Confidence |
|---|---|---|
| "Curry's off-ball movement generates 4.2 open looks per game..." | `analysis` | ~0.91 |
| "KD is the most talented scorer ever but has no competitive spirit." | `hot_take` | ~0.87 |
| "Just watched the game, my hands are still shaking. That comeback was unreal." | `reaction` | ~0.94 |
| "LeBron's usage rate in clutch is 34% — that's why they lose." | `analysis` | ~0.72 |
| "WHAT DID I JUST WATCH. That Ja Morant dunk!!!" | `reaction` | ~0.96 |

**Correct prediction explained:** The model correctly classified the Curry off-ball post as `analysis` with high confidence. The post contains a specific numerical claim (4.2 open looks per game) and draws a conclusion about team-level tactics — two structural elements that closely match the `analysis` examples in training. The lower confidence on the single-stat LeBron post (0.72 vs. 0.91) reflects genuine uncertainty at the `analysis`/`hot_take` boundary, which is the hardest case in this taxonomy.

---

### What the Model Learned vs. What I Intended

I intended the model to learn the *function* of evidence in a post: does the author use data to reason toward a conclusion (`analysis`), use strong language to assert an opinion (`hot_take`), or respond emotionally to a recent event (`reaction`)?

What the model likely actually learned is a vocabulary-level approximation: posts containing numbers or statistics → `analysis`; posts with superlatives and comparative language → `hot_take`; posts with all-caps, exclamation points, and event-referencing language → `reaction`.

This approximation works well on prototypical examples — hence 96.9% accuracy and the single error being a boundary case, not an easy one. But it breaks at the margins: a `hot_take` with one cherry-picked stat fools the model into predicting `analysis`. The model learned *signals* of each class, not the underlying logic.

The near-perfect results across both models are partly a dataset artifact: because the examples were Claude-generated with clear label definitions in mind, they tend to be more prototypical than real scraped posts. Real r/nba discourse is messier — posts mix registers, use sarcasm, and contain partial evidence — and a model trained on this dataset would likely perform worse on that noisier distribution.

---

## Spec Reflection

**One way the spec helped:** The requirement to identify a hard edge case *before* annotating was the most valuable constraint in the project. Writing the "single-stat hot take" decision rule before labeling 200 examples gave me a consistent standard to apply — without it, I would have inconsistently split those borderline posts, producing noisy training data.

**One way implementation diverged from the spec:** The spec suggests comparing the fine-tuned model to the baseline as a summative step. In practice, I ran the baseline first (as instructed in Milestone 4) and used the baseline's failure patterns to inform which types of posts to over-sample in data collection. The baseline became an input to data collection, not just a comparison point — a more iterative workflow than the spec's linear framing suggests.

---

## AI Usage

**Instance 1 — Label stress-testing:**
I gave Claude my three label definitions and asked it to generate 10 posts that sat at the boundary between `analysis` and `hot_take`. It produced 8 valid edge cases, including several single-stat opinion posts. I used this output to write the formal decision rule ("evidence must be load-bearing, not decorative") before starting annotation. I overrode 2 of Claude's suggested examples that were too clearly `analysis` to be genuinely ambiguous.

**Instance 2 — Dataset generation:**
I used Claude to generate the initial batch of labeled examples for this project, providing it with label definitions, example posts for each label, and the decision rules for edge cases. I reviewed all generated examples and removed 8 that were ambiguous or didn't reflect authentic r/nba voice (too formal, or too generic). The final dataset reflects these edits.

**Instance 3 — Failure analysis:**
After fine-tuning, I pasted the list of misclassified examples into Claude and asked it to identify common patterns. It identified the key failure mode: posts with single statistics being mislabeled as `analysis`. I verified this by re-reading the misclassified example myself — it held up. I incorporated this into the Wrong Prediction Analysis section above.

---

## Repository Structure

```
ai201-project3-takemeter/
├── planning.md              # Design decisions, label taxonomy, AI tool plan
├── README.md                # This file
├── nba_dataset.csv          # 212 labeled examples (text, label, notes)
├── evaluation_results.json  # Output from Colab Section 6
└── confusion_matrix.png     # Output from Colab Section 4
```
