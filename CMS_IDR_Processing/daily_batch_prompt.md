# Daily Batch Prompt

Copy everything below the line and paste into Cowork to run today's batch.

---

Run the daily CMS IDR batch.

**Source of truth:** the Project Instructions for this project, plus `CMS_IDR_Processing/reference/idr_format_template.md` and `CMS_IDR_Processing/reference/em_guidelines_2023.md`.

**What to do, in order:**

1. List every file in `CMS_IDR_Processing/01_inbox/`. Each file is one chart. Use the filename (without extension) as the `chart_id`.

2. For each chart:
   a. Read the chart contents.
   b. Produce the 7-section CMS IDR exactly per the Project Instructions and the template.
   c. Write the markdown to `CMS_IDR_Processing/03_output/markdown/<chart_id>.md`.
   d. Write the JSON to `CMS_IDR_Processing/03_output/json/<chart_id>.json` using the schema in the Project Instructions.
   e. Append one row to `CMS_IDR_Processing/06_tracker/idr_tracker.xlsx`:
      `Date | Chart ID | Patient Age | Chief Complaint | E/M Code | MDM | Disposition | Confidence | Review Required | Notes`.
   f. Append one row to `CMS_IDR_Processing/logs/run_log.csv`:
      `timestamp,chart_filename,status,em_code,confidence,human_review_required,notes`.
   g. If `human_review_required = true`, also copy the markdown to `CMS_IDR_Processing/04_review_queue/<chart_id>.md`.
   h. Move the source chart from `01_inbox/` to `02_processing/`. **Do not delete the source.**

3. **Enforcement checklist — apply to every chart:**
   - Extract only what is explicitly documented. Never invent.
   - If a field is missing, write exactly `Not documented.`
   - Prefix abnormal vitals/labs/imaging with `ABNORMAL:`.
   - Prefix contradictions with `CONFLICT:`.
   - Never auto-approve **99285** or critical care — always `human_review_required = true`.
   - If ambiguity would push the level up, **undercode by one level** and flag for review.
   - Confidence < 0.75 → flag for review.
   - 3+ `Not documented.` required fields → flag for review.
   - Disposition admitted / transferred / AMA / expired → flag for review.

4. **Skip rules:**
   - If a chart already has outputs in `03_output/markdown/` and `03_output/json/` with the same `chart_id`, skip it and log `status = skipped`.
   - If a chart errors (unreadable, empty, wrong format), leave the source in `01_inbox/`, log `status = error` with a short reason in `notes`, and continue with the next chart.

5. **Final summary at the end of the run — print in this exact format:**
   ```
   Batch summary (YYYY-MM-DD HH:MM):
   - Total charts found: N
   - Processed: N
   - Flagged for review: N
   - Errors: N
   - Skipped (already done): N
   Review queue:
   - <chart_id> — <one-line reason>
   ...
   ```

Do not ask for confirmation during the batch. Process every chart and print the summary at the end.
