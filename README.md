# AI & Prompts Track — Starter Pack

## What you’ll make
Use prompt engineering to improve or fix a small task and show your reasoning trail.
You’ll work on a broken UI snippet and a buggy Python average calculator.

## You received (this pack)
- `buggy.html` — mobile menu issue
- `buggy.py` — average calculation bug
- `marks.csv` — example input data
- `prompts.md` — notebook to record prompts and outcomes
- `README.md` — this file

---

## Base task (finish this first)

### 1) Fix the UI
- Make the menu open/close on mobile (≤ 640px width).
- Make it keyboard-friendly (toggle via Enter/Space, visible focus, proper `aria-expanded`).

### 2) Fix the Python
- Compute the correct average from `marks.csv`.
- Ignore the header and blank lines.
- Handle bad values gracefully (skip them without crashing).
- Print the average with **two decimals** (e.g., `84.67`).

### 3) Document your prompts using three patterns
- **Role** — tell the model who it is (“You are a front-end accessibility reviewer…”).
- **Constraints** — list limits (no new libs, keep file names, show diff only).
- **Critique → Refine** — ask it to critique the first fix, then refine and re-test.

---

## Bonus (time permitting)
- Accessibility checklist for the menu (focus order, ARIA attributes).
- Two tiny unit tests for the average function, documented via prompts.

---

## Acceptance checklist
- Menu works on **360px** screens; toggles via click **and keyboard**; focus is visible.
- Average is correct to **two decimals**; non-numeric rows skipped without crashing.
- `prompts.md` contains at least **3 prompts** (Role, Constraints, Critique→Refine) with short notes.
- Changes limited to provided files (or clearly listed).

---

## How to run / test

### UI
1. Open `buggy.html` in a browser.
2. Narrow the viewport to 360px–640px.
3. Verify the menu button toggles the menu via mouse **and** keyboard; focus styles are visible.

### Python
```bash
python3 buggy.py
```
- This reads `marks.csv` from the same folder and prints the (currently buggy) average.
- Your fix should print the correct average with **two decimals**.

---

## Submission format
Zip the pack and name it:  
`AI_Dept-Year_Name[_Teammate].zip`

Include `prompts.md`. Submit by *Last Date & Time* as announced.

---

## Rules & disclosures
- AI help encouraged; disclose models/tools used inside `prompts.md`.
- Keep contributions your own; credit any external snippets/templates.
