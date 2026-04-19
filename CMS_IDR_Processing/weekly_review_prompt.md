# Weekly Review Prompt

Run this once a week. It looks at the last 7 days of work, compares what Cowork recommended to what the human coder actually finalized, and suggests improvements.

Copy everything below the line and paste into Cowork.

---

Run the weekly calibration review.

**Goal:** Find patterns in where the automated recommendation disagreed with the human coder, and propose concrete improvements to the Project Instructions.

**What to do:**

1. Look at all charts from the last 7 days:
   - Recommended output lives in `CMS_IDR_Processing/03_output/json/` (this is what Cowork suggested).
   - Finalized charts live in `CMS_IDR_Processing/05_completed/` (this is what the human coder kept).
   - The running tracker is `CMS_IDR_Processing/06_tracker/idr_tracker.xlsx`.
   - The log is `CMS_IDR_Processing/logs/run_log.csv`.

2. For every chart with both a recommendation and a finalized version, compare:
   - Recommended E/M code vs. final E/M code.
   - Recommended MDM complexity vs. final MDM complexity.
   - Any sections the coder rewrote materially.
   - Any `CONFLICT:` or `ABNORMAL:` flags that turned out to be wrong or were missed.

3. Produce a short report titled **"Weekly Calibration — <date range>"** with these sections:

   **A. Numbers**
   - Total finalized charts: N
   - Code agreement rate (recommended code == final code): X%
   - Up-coded by human: N (list chart_ids and the shift, e.g., 99283 → 99284)
   - Down-coded by human: N (list chart_ids and the shift)
   - Review-queue catch rate: of charts the human changed, how many were already flagged? X%

   **B. Patterns**
   - The top 3 reasons the human changed the code (e.g., "missed prescription drug management → moderate risk", "over-weighted a self-limited problem").
   - Any chief complaints or dispositions where the system consistently mis-levels.
   - Any documentation patterns that led to wrong `ABNORMAL:` or `CONFLICT:` flags.

   **C. Concrete fixes**
   Propose specific, small edits to `cowork_project_instructions.md`. For each proposed edit, show:
   - The exact sentence or bullet to add, change, or remove.
   - A one-line reason tied to a real chart from the week.

   **D. Charts to re-audit**
   A short list (max 10) of finalized charts that may have been mis-finalized and should be spot-checked.

4. Rules:
   - Do not modify the Project Instructions automatically. Only propose changes for the user to approve.
   - Only cite charts that actually exist in the folders above.
   - Keep the whole report under ~1 page of plain text.
   - If there are fewer than 5 finalized charts this week, say so and skip sections B and C.
