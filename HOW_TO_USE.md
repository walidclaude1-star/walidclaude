# HOW TO USE — CMS IDR Chart Processing System

A plain-English guide. You do not need to be technical to use this.

---

## What this system does
It takes raw ED chart notes, turns each chart into a clean 7-section CMS IDR, picks a recommended E/M code (99281–99285) with MDM reasoning, flags anything abnormal or uncertain, and tracks everything so you can audit and bill.

---

## One-time setup (do this once)

1. Open your Cowork project.
2. Open the file `CMS_IDR_Processing/cowork_project_instructions.md`.
3. Copy everything inside it.
4. Paste it into the **Project Instructions** field of your Cowork project, then save.
5. That's it. You are ready.

---

## Your daily workflow

### Step 1 — Drop new charts in
- Put all new chart files (PDF, DOCX, TXT, or pasted text) into:
  `CMS_IDR_Processing/01_inbox/`
- Do not rename anything. Keep one chart per file if possible.

### Step 2 — Run the daily batch
- Open the file `CMS_IDR_Processing/daily_batch_prompt.md`.
- Copy everything inside.
- Paste it into Cowork and send.
- Cowork will process every chart in `01_inbox`.

### Step 3 — Pick up your output
After the run, look here:

- `CMS_IDR_Processing/03_output/markdown/` → The clean 7-section IDR for each chart (human-readable).
- `CMS_IDR_Processing/03_output/json/` → Same data in structured form (for billing software, if you want it).
- `CMS_IDR_Processing/04_review_queue/` → **Charts that need your eyes.** Always check this folder first.
- `CMS_IDR_Processing/05_completed/` → Charts already reviewed and finalized.
- `CMS_IDR_Processing/06_tracker/idr_tracker.xlsx` → Running spreadsheet with date, chart ID, code, MDM, confidence, disposition, notes.
- `CMS_IDR_Processing/logs/run_log.csv` → Timestamped log of every chart that was processed.

### Step 4 — Review the review queue
Open each file in `04_review_queue/`. Reasons a chart lands there:
- Low confidence on the E/M level.
- 99285 or critical care was suggested (these always require a human).
- The chart has a **CONFLICT:** or a lot of **Not documented.** fields.
- Abnormal findings that might change the level.

When you finish reviewing a chart:
- Fix anything you need to in the markdown file.
- Move it from `04_review_queue/` to `05_completed/`.
- Update the tracker row if you changed the code.

### Step 5 — Source charts stay safe
Your original chart files are **never deleted**. After processing, they are moved from `01_inbox/` to `02_processing/` and stay there so you always have the source.

---

## Weekly workflow (once a week, 10 minutes)

1. Open `CMS_IDR_Processing/weekly_review_prompt.md`.
2. Copy and paste it into Cowork.
3. Cowork will look at any codes you changed vs. what it recommended, and suggest ways the instructions can be tightened up.
4. Optional: update the Project Instructions based on what it learns.

---

## Folder map (at a glance)
```
CMS_IDR_Processing/
├── 01_inbox/           ← drop new charts here
├── 02_processing/      ← charts currently/just processed (source kept)
├── 03_output/
│   ├── markdown/       ← finished 7-section IDRs
│   └── json/           ← same data, machine-readable
├── 04_review_queue/    ← CHECK THIS FIRST every day
├── 05_completed/       ← reviewed and done
├── 06_tracker/         ← idr_tracker.xlsx
├── reference/          ← format template + 2023 E/M guide
├── logs/               ← run_log.csv
├── cowork_project_instructions.md
├── daily_batch_prompt.md
└── weekly_review_prompt.md
```

---

## Rules Cowork must always follow (they are baked in)
- Only code what is **explicitly documented**. Never invent.
- If something is missing, write exactly: **Not documented.**
- Abnormal values get an **ABNORMAL:** label.
- Contradictions get a **CONFLICT:** label.
- When uncertain, the chart is sent to the review queue.
- **99285 and critical care are never auto-approved.** Human must sign off.
- **Original chart files are never deleted.**

---

## If something looks wrong
- Check `logs/run_log.csv` — it shows every chart and the status.
- Any chart with `status = error` stays in `01_inbox/` so you can try again.
- If a batch didn't finish, just run the daily prompt again. It will skip what's already done.
