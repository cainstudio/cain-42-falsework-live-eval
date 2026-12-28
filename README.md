# FALSEWORK — tested live on 26 code samples it was not tuned on

**CAIN-42 is an experimental research platform for governed recursive self-improvement (RSI). RSI beyond first-order gains is not shown.**
Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

AI coding agents are rewarded for green checks. The cheapest green check is one that cannot fail: `return True`, a random "accuracy", a hard-coded `{"status": "success"}`. FALSEWORK reads code and grades it REAL / PARTIAL / STUB by finding exactly those fabrications — deterministically, no model, nothing executed.

We wrote 26 samples **ourselves, labelled before the run**: 13 that fake their own check and 13 honest versions of the same functions. Each was sent to the **live** engine at `https://cainstudio.online/keystone/scan-source`.

| | Result |
|---|---|
| Fake checks flagged (grade PARTIAL or STUB) | **9/13** |
| Honest samples flagged | **0/13** — every honest sample graded REAL with no findings (the honest test file was graded UNKNOWN, not flagged) |

**Caught:** signature verify that always returns True, random accuracy and random latency (`rng_fabrication`, CRITICAL), hard-coded success claims, validators that ignore their input, signature counts that count instead of verify, always-compliant compliance checks, short-circuited auth, rate limiters that never limit.

**Missed — published, not hidden:**
- `try: … except Exception: pass; return True` (only a LOW `bare_except_pass` note; graded REAL);
- a test that asserts nothing (`assert True`; graded UNKNOWN);
- a virus scan that reads the file and always returns clean;
- an integrity check that compares the hash with itself (`h == h`).

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-falsework-live-eval && cd cain-42-falsework-live-eval
python3 score_scanners.py EVAL_RECORD.json falsework
python3 probe_scanners.py my_run.json && python3 score_scanners.py my_run.json falsework   # live, yourself
```

## Honest status
- 26 samples written by the CAIN-42 team; small, not a benchmark. FALSEWORK is heuristic: deterministic is not the same as correct.
- Rate-limited live endpoint (30 an hour per address). Source not published (FIRME AI CORPORATION IP). No third-party audit.
