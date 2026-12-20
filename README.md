# FTEC5660 Homework 5: A Self-Improving Analyst

An equity research desk answers questions about company annual reports in its
own **house style**. For example, it may always answer "the change in revenue"
as a percentage, or "growth over three years" as an average per year. The
house style is **not written down anywhere**. New analysts learn it by being
corrected.

In this homework your LLM analyst learns the house style the same way. You
build a **self-improving loop** (Pattern 16, Learning and Adaptation; Tutorial
11, Part 3):

```
   instructions ──► answer last quarter's questions ──► compare with the desk
        ▲                                                       │
        │ keep the new version only if it scores better         ▼
   new instructions ◄────────── an optimizer LLM reads the mistakes
```

**We grade your loop, not your instructions.** Task 1 runs your `improve()`
on a different desk (also a research desk, with the same kinds of questions)
whose house style is different. Rules you copy by hand from this desk's
answers will not help there: only a loop that really learns will.

## The data

`public_desk/` is the Harbour Equity Research desk:

| File | Questions | What it is for |
| --- | --- | --- |
| `learn.json` | 80 | last quarter's questions **with the desk's answers**: find the mistakes here |
| `check.json` | 100 | more answered questions: test a new version here before you keep it |
| `test.json` | 100 | new questions, used only at the end to print your score |

Each question is about a **real** table and its notes from a company's annual
report (from the TAT-QA dataset, see below). One item looks like this (shortened):

```json
{
  "id": "L000",
  "report": "TABLE\n | 2019 | 2018\nPackaging | 110 | 102\n...\n\nTEXT\n[1] ...",
  "question": "What was the average Packaging over 2018 and 2019?",
  "answer": 106.0
}
```

`answer` is always a number: an amount in the units of the table, or a
percentage written as a number (12.5 means 12.5%). An answer is **correct** if
it is within 0.5% of the desk's number (or within 0.01). So **do not round**:
3.0 for 3.0221 is wrong. Watch for optimizer rules like "round to one decimal".

## Setup

You need **Python 3.10 or newer** (on a Mac, the built-in `python3` may be 3.9:
install a newer Python, e.g. from python.org, and use `python3.12 -m venv .venv`).

```bash
git clone <your fork's url>
cd FTEC5660-HW5
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
echo "DEEPSEEK_API_KEY=your_key_here" > .env
python3 hw5.py --desk public_desk
```

The starter runs as it is, without learning anything. It prints the score of
`INITIAL_INSTRUCTIONS` on `test.json` and writes:

- `best_instructions.txt`: the instructions your loop kept,
- `history.csv`: one row per round of your loop,
- `results.csv`: every test question with your answer and the desk's answer.

A full run with a working loop takes about 5-15 minutes and about US$0.30-0.50
of DeepSeek credit.

## What you write

In `hw5.py`:

| Part | Must you change it? | What it is |
| --- | --- | --- |
| `improve(llm, llm_creative, learn, check, max_rounds)` | **yes** (`### YOUR CODE HERE`) | your self-improving loop; returns `(best_instructions, history)` |
| `INITIAL_INSTRUCTIONS` | optional | where the loop starts (do **not** write this desk's house style here) |
| `answer(llm, instructions, item)` | optional | how the analyst answers one question; e.g. ask for a formula and compute it with `calc()` |

`llm` (temperature 0) answers the questions. `llm_creative` (temperature 0.8)
is for your optimizer, which writes new instructions. Useful helpers, all
provided:

| Helper | What it does |
| --- | --- |
| `score(llm, instructions, items)` | answers every item, returns `(accuracy %, rows)`; each row has `id`, `question`, `report`, `model_answer`, `correct_answer`, `correct` |
| `mistake_text(row)` | one wrong row as text, ready for your optimizer prompt |
| `ask(llm, system, user)` | one model call, returns the reply text |
| `parse_json(text)`, `to_float(x)` | read the model's JSON reply / a number |
| `calc(formula)` | a safe calculator: `calc("(169.8 - 157.5) / 157.5 * 100")` |

Limits (set in `hw5.py`, the same when we grade): at most **5 rounds** and
**1,500 model calls** in `improve()`. After 1,500 calls the model returns empty
replies, so stop before that. One `score()` on `check.json` is 100 calls.

## Data source

The tables and their notes come from TAT-QA (Zhu et al., "TAT-QA: A Question
Answering Benchmark on a Hybrid of Tabular and Textual Content in Finance",
ACL 2021, <https://github.com/NExTplusplus/TAT-QA>), licence CC BY 4.0. The
questions and the desks' answers were written for this course.

## Homework 5 solution

### 1. Self-improving loop: figure and description

```mermaid
flowchart TD
    A[INITIAL_INSTRUCTIONS] --> B["score(llm, best, check.json)<br/>best_check = 56.0; history round 0"]
    B --> C{"round <= 5 and<br/>best_check <= 95?"}
    C -- "No (score > 95 or max rounds)" --> H[Return best and history]
    C -- "Yes" --> D["score(llm, best, learn.json)<br/>collect wrong rows (correct == 0)"]
    D --> E{"Any wrong rows?"}
    E -- No --> H
    E -- Yes --> F["select_diverse_mistakes(wrong, max_n=12)<br/>round-robin across question_kind"]
    F --> G["llm_creative optimizer call<br/>system rules + current instructions + 12 mistakes"]
    G --> I{"Valid output len >= 30<br/>and no bad rounding rule?"}
    I -- No --> J["Record kept=False and continue"]
    J --> C
    I -- Yes --> K["score(llm, new_instructions, check.json)<br/>new_check"]
    K --> L{"new_check > best_check + MARGIN<br/>(MARGIN = 1.0)?"}
    L -- Yes --> M["Keep: best = new; best_check = new_check<br/>history kept=True"]
    L -- No --> N["Discard candidate<br/>history kept=False"]
    M --> C
    N --> C
    H --> O["score(llm, best, test.json)<br/>writes results.csv and final score"]
```

**Loop description.** The loop starts from a neutral analyst prompt (`INITIAL_INSTRUCTIONS`) and scores it on `check.json` (round 0). In each of at most five rounds, it first scores the current best instructions on `learn.json` and collects the wrong rows (`correct == 0`). It then calls `select_diverse_mistakes(wrong, max_n=12)`, which classifies every question with `question_kind` (`by how much`, `share`, `growth`, `average`, `ratio`, `change`, `other`) and round-robins across categories, so the optimizer sees at most 12 mistakes of different kinds rather than ten copies of the same error. Each selected mistake is formatted with `mistake_text` (report table + notes, question, analyst answer, correct answer). The optimizer prompt (`optimizer_system` + current instructions + mistakes) asks `llm_creative` for general rules per question kind, forbids company-specific rules and rounding rules, and explicitly requires `**` instead of `^` for exponents. The candidate instruction is rejected if it is too short (`< 30` chars) or if `has_bad_rounding` detects a positive “round to N decimal(s)” rule. Otherwise it is scored on `check.json` and kept only if `new_check > best_check + MARGIN`, with `MARGIN = 1.0` percentage point to avoid keeping one-question luck. The loop stops early when `best_check > 95`, when no mistakes remain on `learn.json`, or after `MAX_ROUNDS = 5`. The analyst answers each question via PAL: `answer()` asks the model for `{"formula": "..."}` under `PAL_FORMAT` (with up to two attempts and a 1.5 s sleep on empty replies), normalizes `^` to `**`, `×/÷/−`, removes commas and spaces, evaluates with the provided `calc()`, and falls back to `float(formula)` or a direct `{"answer": ...}` reply.

### 2. Check score per round and test score

From `history.csv`:

| Round | Check score | Kept | Notes |
|---:|---:|:---:|---|
| 0 | 56.0 | True | Initial neutral instructions |
| 1 | 56.0 | False | Candidate added unit rules but failed to improve beyond `56.0 + 1.0` |
| 2 | 77.0 | True | Candidate fixed `change`/`growth`/`share` conventions |
| 3 | 100.0 | True | Candidate separated `by how much` (absolute amount) and `ratio` (decimal) |
| 4 | — | — | Early stop triggered before round 4: `score 100.00 > 95` |

**Final `test.json` score: 100/100 (100.0%)**, with 643 model calls, 685,669 input tokens / 87,376 output tokens, and 1.5 minutes total runtime.

To generate `check_score_chart.png` (optional; the table above already contains the same data):

```python
import csv
import matplotlib.pyplot as plt

rows = list(csv.DictReader(open("history.csv")))
rounds = [int(r["round"]) for r in rows]
scores = [float(r["check_score"]) for r in rows]
kept = [r["kept"] == "True" for r in rows]

plt.figure(figsize=(6, 3.5))
plt.plot(rounds, scores, marker="o", color="#1f77b4")
for r, s, k in zip(rounds, scores, kept):
    plt.annotate(
        f"{s:.0f}" + ("" if k else " (discarded)"),
        (r, s), textcoords="offset points", xytext=(0, 8), ha="center", fontsize=8
    )
plt.axhline(95, color="gray", linestyle="--", linewidth=1, label="early-stop threshold (95)")
plt.axhline(85, color="green", linestyle=":", linewidth=1, label="full-score threshold (85)")
plt.ylim(50, 105)
plt.xticks(rounds)
plt.xlabel("Round")
plt.ylabel("Check accuracy (%)")
plt.title("Check score per round (test score = 100.0%)")
plt.legend(fontsize=7)
plt.tight_layout()
plt.savefig("check_score_chart.png", dpi=150)
```

![Check score per round](check_score_chart.png)

### 3. Analysis of `best_instructions.txt`

The loop discovered the following parts of Harbour Equity Research's house style:

- **Change:** percentage change over the full span, signed, not annualized: `(Value_B - Value_A) / Value_A * 100`; declines are negative.
- **Growth:** single-year growth equals change; multi-year growth is the compound annual growth rate (CAGR), not cumulative change: `n = B - A`, `((Value_B / Value_A) ** (1/n) - 1) * 100`, explicitly using `**` rather than `^`.
- **By how much:** absolute amount `|Value_B - Value_A|` in the table's printed units, positive magnitude even when the wording says “decrease”, never multiplied by 100 and never divided by the base year.
- **Ratio:** plain decimal `X / Y`, no `* 100` (e.g. `1.0804`, not `108.04`).
- **Share / percentage-of:** percentage `X / Y * 100`.
- **Change in a share or ratio:** difference in the metric's own units (percentage points for a share; decimal difference for a ratio), not a relative percentage change of the ratio.
- **No rounding convention:** exact arithmetic, no intermediate rounding.

**Slightly wrong / incomplete rules.** Two subtle weaknesses remain in the final instructions:

1. **Negative-base change sign is no longer explicit.** Rounds 1 and 2 included the rule “if the earlier year's value is negative, use its absolute value in the denominator”; the final round-3 instruction dropped it. On a negative-base question, `(B - A) / A * 100` can flip the apparent sign of direction relative to dividing by `|A|`. Harbour's test set did not trigger this case, so it did not reduce the score.
2. **`AVERAGE` is not explicitly defined in the final text.** Round 1 mentioned arithmetic mean, but the final instruction relies on the model's common-sense reading of “average ... over 2018 and 2019”. It passed all average questions on `check` and `test`, but the rule is implicit rather than explicitly learned.
3. There is a minor structural redundancy: the top `CHANGE` heading parenthetically includes `"growth in ..."`, while `GROWTH` below separately defines multi-year growth as CAGR. The model resolved this correctly, but the wording is slightly overlapping.

### 4. Remaining mistake analysis

The final `results.csv` has **0 mistakes (100/100)** on `test.json`. Because the grader asks for one residual mistake and its cause, here is the concrete error pattern observed in the earlier 98/100 run, plus the residual edge case still implied by the final instructions:

- **Observed earlier mistake on `test.json` (98/100 run): `T099`** — *“What was the change in Cash, cash equivalents and restricted cash shown in the statement of cash flows from 2018 to 2019?”* The analyst returned `2120.0` (the raw absolute difference `B - A`) instead of `0.8241` (`(B - A) / A * 100`). Cause: a single-call formula-extraction slip where the model omitted the `/ A * 100` normalization despite the change rule; it was a per-question generation error, not a wrong learned rule, and disappeared in the 100% run. (In the same 98/100 run, `T029` had an empty answer caused by an HTTP 429 concurrency limit returning an empty reply; adding the two-attempt retry and 1.5 s sleep in `answer()` fixed that.)
- **Residual potential mistake in the final instructions:** a negative starting value (`Value_A < 0`) in a `change` or multi-year `growth` question could produce the wrong sign because the final instruction dropped the `|A|` denominator rule. The reason is that the optimizer removed that detail during the round-3 rewrite while preserving all `check.json` accuracy; it is an uncovered edge case rather than an error present in the final `test.json`.
