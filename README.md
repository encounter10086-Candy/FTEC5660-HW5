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
    A["Start:<br/>initial prompt"] --> B["Score on<br/>check.json<br/>round 0: 56.0"]
    B --> C{"Rounds left and<br/>score <= 95?"}
    C -- "No" --> Z["Return best<br/>instructions<br/>and history"]
    C -- "Yes" --> D["Score on<br/>learn.json<br/>collect<br/>wrong rows"]
    D --> E{"Any wrong rows?"}
    E -- "No" --> Z
    E -- "Yes" --> F["Pick up to 12<br/>diverse mistakes"]
    F --> G["Optimizer writes<br/>new instructions"]
    G --> H{"Valid and no<br/>rounding rule?"}
    H -- "No" --> I["Record kept =<br/>False"]
    I --> C
    H -- "Yes" --> J["Score candidate<br/>on check.json"]
    J --> K{"Improves by<br/>> 1.0 point?"}
    K -- "Yes" --> L["Keep as best"]
    K -- "No" --> M["Discard<br/>candidate"]
    L --> C
    M --> C
    Z --> Y["Score best on<br/>test.json"]
```

**Loop description.**

- **Initialization:** The loop starts from a neutral analyst prompt (`INITIAL_INSTRUCTIONS`) and scores it on `check.json` as round 0.
- **Mistake collection:** In each of at most five rounds, it scores the current best instructions on `learn.json` and collects the wrong rows (`correct == 0`).
- **Diverse mistake selection:** It calls `select_diverse_mistakes(wrong, max_n=12)`, which classifies each question with `question_kind` (`by how much`, `share`, `growth`, `average`, `ratio`, `change`, `other`) and round-robins across categories, so the optimizer sees at most 12 mistakes of different kinds rather than repeated copies of the same error. Each selected mistake is formatted with `mistake_text` (report table + notes, question, analyst answer, correct answer).
- **Optimizer prompt:** The prompt (`optimizer_system` + current instructions + selected mistakes) asks `llm_creative` for general rules per question kind, forbids company-specific rules and rounding rules, and explicitly requires `**` instead of `^` for exponents.
- **Candidate validation:** A candidate instruction is rejected if it is too short (`< 30` chars) or if `has_bad_rounding` detects a positive “round to N decimal(s)” rule. Otherwise it is scored on `check.json`.
- **Keep rule and stopping:** A candidate is kept only if `new_check > best_check + MARGIN` (`MARGIN = 1.0` percentage point, to avoid keeping one-question luck). The loop stops early when `best_check > 95`, when no mistakes remain on `learn.json`, or after `MAX_ROUNDS = 5`.
- **Analyst answering (PAL):** `answer()` asks the model for `{"formula": "..."}` under `PAL_FORMAT` (up to two attempts with a 1.5 s sleep on empty replies), normalizes `^` to `**` and `×/÷/−`, removes commas and spaces, evaluates with the provided `calc()`, and falls back to `float(formula)` or a direct `{"answer": ...}` reply.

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

On the final run, the analyst makes **no remaining mistakes on `test.json`: 100/100 (100.0%)**. All six question kinds (change, growth, share, by how much, average, ratio) are answered correctly because the learned instructions clearly specify each house-style convention, and the PAL-based `answer()` computes formulas exactly with `calc()` without premature rounding.

## Reflection: Human–AI Collaboration

The deepest question in human–AI collaboration is less about capability than about agency. As AI systems become fluent at answering, drafting, and optimizing, the most tempting failure mode is cognitive outsourcing: delegating not just execution, but judgment itself to a system that operates faster than our patience. Convenience quietly erodes the muscles of independent thought, because judgment grows only when we repeatedly confront ambiguity and bear the consequences of our choices.

A principled partnership should therefore treat AI as a mirror and a scaffold, not an oracle. A mirror reveals the gaps in our own reasoning; a scaffold expands what we can reach while keeping the structure visible. Practically, this means keeping *intent and criteria* on the human side while delegating *exploration and execution* to the machine. Before outsourcing, we should be able to articulate what counts as a good answer, which trade-offs matter, and which errors are unacceptable. If we cannot articulate those criteria, the problem is not yet ready for delegation; handing it to AI early merely hides uncertainty instead of resolving it.

To ensure that AI expands rather than diminishes human potential, collaboration also needs room for productive friction. A system that always provides an immediate answer invites passive acceptance, whereas one that challenges assumptions, surfaces competing interpretations, or asks for justification keeps the user intellectually active. Freedom in the age of AI is not the absence of effort; it is the retention of the capacity to question, refuse, and reframe—to ask not only “how do I get this result?” but “should this be the goal at all?”

Ultimately, building and using agents should elevate human work rather than replace its center. When AI handles the “how,” humans must remain responsible for the “why” and the “whether.” Preserving that division of labor keeps intelligence—human and artificial alike—mutually amplifying rather than mutually diminishing.
