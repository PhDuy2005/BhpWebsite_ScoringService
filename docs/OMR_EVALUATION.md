# OMR Evaluation Plan

This is a measurement plan, not a report of completed measurements. The repository currently has no documented, authorized, de-identified and ground-truthed evaluation corpus or reproducible benchmark run. Do not publish accuracy or performance values until the plan is executed and the dataset owner approves its use.

## Dataset and ground truth

- Obtain written authorization for every source and retain no identifiable student records in the evaluation set. Prefer purpose-created synthetic sheets; otherwise de-identify scans before they enter the test environment.
- Cover the supported answer-sheet template and realistic scan conditions: blank and marked bubbles, weak marks, erasures, multiple marks, skew, rotation, crop, blur, contrast variation, and multi-page PDFs. Record the template revision and scan-generation/scanner conditions.
- Record one row per page with a stable non-identifying sample ID, input type, template version, known page count, expected candidate ID and exam code, and expected mark state for every answer position. Include explicit blank, multiple-mark and ambiguous labels.
- Have two reviewers independently label expected results and adjudicate disagreements before scoring. Keep labels and evaluation inputs separate from development examples; freeze a held-out set before threshold or template tuning.
- Store the corpus in access-controlled storage with a retention date and deletion owner. Never commit source scans, labels containing personal data, or debug images from real student papers.

## Measurements

1. **Candidate ID exact-match accuracy:** exact identifier matches / pages with a valid ground-truth identifier. Report invalid/blank outputs separately.
2. **Exam code exact-match accuracy:** exact code matches / pages with a valid ground-truth exam code. Report missing and invalid codes separately.
3. **Answer recognition:** report exact page-level answer-sheet match and per-question/per-character accuracy separately for MCQ, TFQ and SAQ. For MCQ, also report exact-set accuracy for multiple marks. Count blank, multiple-mark and ambiguous cases as distinct outcomes; do not silently drop them from denominators.
4. **Page failure rate:** pages producing a page-level failed response / all submitted pages. Distinguish transport/job failures from page recognition failures and downstream identity/import failures.
5. **Latency:** measure wall-clock time from request dispatch to each page result and to stream completion. Report per-page distribution (median and p95) plus total duration and pages/second for multi-page PDFs. Keep file decode, rasterization and image-write work in the measured end-to-end interval; optionally report stage timings separately if instrumented.

Recognition metrics stop at raw identifiers and marks returned by Scoring Service. Final grading correctness is an Exam Service concern and needs a separate end-to-end evaluation with known exam keys and identity mappings.

## Reproducibility record

For each run, record:

- Git commit and coordinate-template revision.
- Dataset version, authorization/de-identification status, sample count and held-out split.
- OS, CPU, RAM, Python, OpenCV, NumPy, PyMuPDF and gRPC versions; container image digest if used.
- Image dimensions/resolution, PDF page count, and the same storage/network topology expected by the deployment.
- Exact command or API/gRPC request, warm-up policy, repetitions, timeout and any excluded cases with reasons.
- Confusion matrices or per-class counts for blank, selected, weak, multiple and ambiguous states, plus aggregate metrics and confidence intervals.

Do not describe a single-machine timing run as a general performance guarantee. Re-run after changes to templates, preprocessing, dependencies or runtime hardware. Publish only aggregate results that do not reveal the underlying records.
